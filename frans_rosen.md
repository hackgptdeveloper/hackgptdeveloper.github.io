
As explained by Frans Rosen here:   https://youtu.be/rAuuN0OohJc?list=PLF7SwQkB7f_-fHwHur637ACYlNjYux5AD&t=1518

the above two URL does matter in differences in being process by the backend, please explain.



The two URLs differ in **where the `?` and `&` are recognized as URL delimiters**—at the outer HTTP/routing layer, or later inside the application after percent-decoding. That difference is what lets the second URL smuggle attacker-controlled query parameters into an internal API request.

## 1. First URL: normal query string

```http
/api/v3/invoices/123?FUZZ=x&
```

The HTTP parser sees:

```text
path  = /api/v3/invoices/123
query = FUZZ=x&
```

So the route

```text
/api/v3/invoices/{id}
```

captures:

```text
id = 123
```

The `FUZZ=x` parameter is a normal query parameter on the outer request. In Frans Rosén’s example, the outer handler makes an internal call like:

```js
route('/api/v3/invoices/{id}', () => {
  return api.call(
    `http://internal-api/api/v1/invoices/${id}?token=${userToken}`
  )
})
```

Because the handler only interpolates `{id}` and its own `token`, the normal query parameter `FUZZ=x` is **not forwarded** to the internal API. The internal request remains:

```http
http://internal-api/api/v1/invoices/123?token=<userToken>
```

That is why ordinary query-parameter fuzzing on this endpoint has no effect.

## 2. Second URL: encoded delimiters inside the path

```http
/api/v3/invoices/123%3fFUZZ%3dx%26
```

Decoded:

```text
%3f = ?
%3d = =
%26 = &
```

So the decoded value is:

```text
123?FUZZ=x&
```

But critically, the outer HTTP parser does **not** see a literal `?` in the request target. It sees `%3f` as part of the path. Therefore:

```text
path  = /api/v3/invoices/123%3fFUZZ%3dx%26
query = (none)
```

The router matches:

```text
/api/v3/invoices/{id}
```

and, depending on the framework, the percent-decoded path parameter becomes:

```text
id = 123?FUZZ=x&
```

The application then interpolates that “ID” into the internal URL:

```http
http://internal-api/api/v1/invoices/123?FUZZ=x&?token=<userToken>
```

Now the decoded `?` and `&` become **real query delimiters inside the internal request**. The internal API sees attacker-controlled query parameters that the outer endpoint never intended to forward.

That is the core issue: **encoded URL delimiters are hidden from the outer parser, decoded into a route parameter, and then become active delimiters again when that parameter is interpolated into an internal URL.**

## Why this matters

This is often called **query smuggling**, **encoded-delimiter injection**, or a **URL parser differential**.

The internal API expects:

```http
/api/v1/invoices/123?token=<userToken>
```

But after smuggling, it may receive:

```http
/api/v1/invoices/123?token=attackerValue&token=<userToken>
```

or something similar. If the internal API uses the first `token` parameter, or if duplicate parameters are handled inconsistently, authentication can break or be bypassed. In the talk, even injecting a harmless `FUZZ=x` caused the internal API to return `access denied`, proving that the parameter reached the internal request and affected token handling.

The key point is:

| URL | Outer parser | Captured ID | Internal effect |
|---|---|---|---|
| `/api/v3/invoices/123?FUZZ=x&` | query string is `FUZZ=x&` | `123` | `FUZZ` is not forwarded |
| `/api/v3/invoices/123%3fFUZZ%3dx%26` | no query string; encoded characters are in the path | `123?FUZZ=x&` | `FUZZ=x` becomes part of the internal query string |

So the difference is not cosmetic: the first URL is a normal request with an extra query parameter, while the second hides URL syntax inside the path parameter and causes **internal query-string injection** when the application constructs the downstream request.






The core idea from Frans Rosén's talk is that **API gateways and backend servers often disagree on how they parse URLs**. By exploiting this **URL parser differential**—specifically the handling of percent-encoded characters (`%3f` for `?`, `%26` for `&`, `%23` for `#`)—attackers can **smuggle malicious query parameters or eliminate security tokens in internal API calls**, leading to severe vulnerabilities like authentication bypass and account takeover.

Here's a breakdown of the key ideas and techniques from the presentation, along with additional examples for a clearer explanation.

### 🔑 Key Ideas & Techniques from the Talk

#### 1. The Core Mechanism: Percent-Encoding Bypasses the Outer Parser
The fundamental trick relies on hiding URL delimiters inside a path parameter.

*   **Original Text/Idea**: Rosén demonstrates sending a valid ID, but fuzzing with query parameters:
    *   `/api/v3/invoices/123?FUZZ=x&` (Normal query parameter, ignored by outer handler)
    *   `/api/v3/invoices/123%3fFUZZ%3dx%26` (Encoded delimiters hidden in the path)

*   **Explanation**: The outer HTTP parser does not recognize the encoded `%3f` as a query string delimiter. It treats the entire decoded value (`123?FUZZ=x&`) as the `{id}` path parameter. When the application later interpolates this "ID" into an internal API call, the decoded characters become **active query delimiters**, injecting the attacker's parameters into the downstream request.

*   **Additional Example**: The application receives the request and extracts the `id` parameter. If the framework decodes the path parameter, `id` becomes `123?FUZZ=x&`. The backend code then constructs an internal URL like `http://internal-api/v1/invoices/{id}?token=SECRET`. The resulting request is `http://internal-api/v1/invoices/123?FUZZ=x&?token=SECRET`. The internal API now sees two `token` parameters (or one `FUZZ` and one `token`), and its behavior depends on which one it prioritizes.

#### 2. The "Aha!" Moment: Detecting Internal Parameter Injection
A subtle but crucial indicator is that a seemingly harmless parameter injection changes the application's behavior, revealing how internal authentication works.

*   **Original Text/Idea**: After injecting `FUZZ=x`, the attacker receives an "access denied" error. Rosén explains: *"this is an indicator that token that we sent in as X made the request saying access denied... this tells us that token parameter is used for authenticating you on the internal area"*.

*   **Explanation**: The "access denied" message is a **feedback oracle**. It confirms the smuggled parameter (`FUZZ` or `token`) reached the internal API and interfered with its authentication logic, proving the injection was successful.

*   **Additional Example**: An internal API expects `token=VALID`. If the attacker injects `%3ftoken=INVALID%26`, the internal URL becomes `.../invoices/123?token=INVALID&?token=VALID`. If the API uses the first `token` parameter it finds, it will validate `INVALID` and return "access denied." This confirms the attacker can control the internal query string.

#### 3. Weaponization: Token Elimination via Fragment Injection (`%23`)
Once query smuggling is confirmed, the attacker can use a similar technique to **remove** the security token entirely from the internal request.

*   **Original Text/Idea**: Rosén shows how to eliminate the token by using path traversal and a fragment sign: *"we can also eliminate query strings by using fragments on percentage 23 is URL encoded fragment sign... this happened for real so what we do is basically run this on the posting list and suddenly a toast gives us theta"*. He confirms the impact: *"now when we use the fragment sign from this endpoint eliminating the token parameter we actually get paid and not only they that we get all the invoices for all their times"*.

*   **Explanation**: A fragment (`#`) tells the parser to ignore everything that follows it. By injecting an encoded `%23` into the path, the attacker can truncate the internal URL before the `?token=...` part. This is combined with **path traversal** (`%2e%2e%2f` for `../`) to escape the intended `/invoices/` endpoint and target other internal APIs (e.g., `/accounts`) that may not require authentication, or have broken authentication logic.

*   **Additional Example**: The internal URL would normally be `http://internal-api/v1/invoices/123?token=SECRET`. By injecting a payload like `%2e%2e%2faccounts%23`, the path parameter becomes `../accounts#`. The internal URL is now `http://internal-api/v1/accounts#?token=SECRET`. The `#` makes the `?token=SECRET` part a fragment, so it is **not sent to the server**. The internal API receives a request to `/v1/accounts` with **no token at all**. If this endpoint has weaker authentication (or none), the attacker can access sensitive data (e.g., all invoices or accounts).

### 💡 Extended Examples for Better Understanding

| Technique | Payload Example | What the Outer Parser Sees | What the Internal API Receives | Potential Impact |
| :--- | :--- | :--- | :--- | :--- |
| **Query Smuggling (Detection)** | `/api/v3/invoices/123%3fFUZZ%3dx%26` | Path: `/api/v3/invoices/123%3fFUZZ%3dx%26`<br>Query: (none) | `.../invoices/123?FUZZ=x&?token=VALID` | Confirms parameter injection; may cause errors or behavior changes. |
| **Query Smuggling (Override)** | `/api/v3/invoices/123%3ftoken%3dATTACKER%26` | Path: `/api/v3/invoices/123%3ftoken%3dATTACKER%26`<br>Query: (none) | `.../invoices/123?token=ATTACKER&?token=VALID` | If the API uses the first `token`, authentication is bypassed with the attacker's value. |
| **Token Elimination (Fragment)** | `/api/v3/invoices/123%23` | Path: `/api/v3/invoices/123%23`<br>Query: (none) | `.../invoices/123#?token=VALID` | The token becomes a fragment and is not sent; if the endpoint doesn't strictly require it, access may be granted. |
| **Token Elimination + Path Traversal** | `/api/v3/invoices/%2e%2e%2faccounts%23` | Path: `/api/v3/invoices/%2e%2e%2faccounts%23`<br>Query: (none) | `.../v1/accounts#?token=VALID` | The token is stripped, and the request targets a different, potentially unprotected endpoint. |

In summary, the presentation illustrates a powerful methodology: by understanding and exploiting **differences in URL parsing**, attackers can transform a benign-looking path parameter into a vector for **internal parameter injection and authentication bypass**.
