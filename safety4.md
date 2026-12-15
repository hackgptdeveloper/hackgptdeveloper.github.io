
In Sakana AI’s **Continuous Thought Machine (CTM)** (Darlow et al., NeurIPS 2025, `arXiv:2505.05522`), computation unfolds over a decoupled internal timeline of discrete **"ticks"** $t \in \{1, \dots, T\}$.

Unlike a standard recurrent neural network where a hidden state vector $h_t$ is updated and directly read out, a CTM separates **instantaneous neural activity** (handled by private Neuron-Level Models) from **long-term relational representation** (encoded in a pairwise temporal synchronization matrix).

---

### Core State Variables & Dimensions

Before entering the tick loop, an input (e.g., an image or token sequence) is passed through a standard feature backbone (such as a ResNet or patch embedder) to produce spatial/sequential feature representations $F$, which are linearly projected into cross-attention **Keys** $K$ and **Values** $V$:

$$K = W_K F, \qquad V = W_V F$$

Inside the CTM core with $D$ neurons and a memory window of length $M$, the state at internal tick $t$ consists of:

* **Post-activation state vector:** $\mathbf{z}^t \in \mathbb{R}^D$
* **Pre-activation history buffer:** $\mathbf{A}^t \in \mathbb{R}^{D \times M}$ (storing the last $M$ pre-activations for every neuron)
* **Post-activation history trace:** $\mathbf{Z}^t = \begin{bmatrix} \mathbf{z}^1 & \mathbf{z}^2 & \dots & \mathbf{z}^t \end{bmatrix} \in \mathbb{R}^{D \times t}$

*(At $t = 0$, $\mathbf{z}^0 \in \mathbb{R}^D$ and $\mathbf{A}^0 \in \mathbb{R}^{D \times M}$ are initialized as learnable parameters.)*

---

### Step-by-Step Mathematical Flow Inside Tick $t$

A single internal tick $t$ executes **six sequential operations** that form a closed feedback loop:

#### Step 1: Compute Pairwise Neural Synchronization ($\mathbf{S}^t$)

First, the CTM measures which pairs of neurons $(i, j)$ have been firing together over the internal timeline up to tick $t$. Instead of reading the snapshot $\mathbf{z}^t$, it computes a **decayed temporal inner product** across their post-activation histories.

For each sampled neuron pair $(i, j)$, a learnable decay rate $r_{ij} \ge 0$ constructs an exponential weighting vector $\boldsymbol{\tau}_{ij}^t \in \mathbb{R}^t$ that prioritizes recent ticks over distant ones:

$$\boldsymbol{\tau}_{ij}^t = \begin{bmatrix} \exp(-r_{ij}(t - 1)) & \exp(-r_{ij}(t - 2)) & \cdots & \exp(0) \end{bmatrix}^\top$$

The scalar synchronization $S_{ij}^t$ between neuron $i$ and neuron $j$ at tick $t$ is the normalized dot product of their history traces weighted by $\boldsymbol{\tau}_{ij}^t$:

$$S_{ij}^t = \frac{\sum_{k=1}^{t} \exp(-r_{ij}(t - k)) \, z_i^k z_j^k}{\sqrt{\sum_{k=1}^{t} \exp(-r_{ij}(t - k))}}$$

*(Note: In implementation, rather than storing an infinitely growing matrix $\mathbf{Z}^t$, this is computed in $O(1)$ memory per tick via recursive running numerator and denominator accumulators.)*

---

#### Step 2: Sub-Sample Synchronization Representations ($\mathbf{S}_{\text{action}}^t$ and $\mathbf{S}_{\text{out}}^t$)

Computing all $D \times D$ pairs is quadratic ($O(D^2)$). Instead, at initialization, the CTM randomly selects two fixed subsets of neuron pairs:

* $D_{\text{action}}$ pairs to form the **action/attention representation** $\mathbf{S}_{\text{action}}^t \in \mathbb{R}^{D_{\text{action}}}$
* $D_{\text{out}}$ pairs to form the **output representation** $\mathbf{S}_{\text{out}}^t \in \mathbb{R}^{D_{\text{out}}}$

---

#### Step 3: Generate Cross-Attention Query & Glance at Input ($\mathbf{o}^t$)

The action synchronization vector $\mathbf{S}_{\text{action}}^t$ is projected into a query vector $\mathbf{q}^t$ to decide *where* in the external input features the model should look during tick $t$:

$$\mathbf{q}^t = W_{\text{in}} \, \mathbf{S}_{\text{action}}^t$$

Multi-head cross-attention then retrieves an observation vector $\mathbf{o}^t$ from the static input keys $K$ and values $V$:

$$\mathbf{o}^t = \text{Attention}\left(Q = \mathbf{q}^t,\; K,\; V\right) = \text{Softmax}\left(\frac{\mathbf{q}^t K^\top}{\sqrt{d_k}}\right) V$$

---

#### Step 4: Mix Observation & Current Activity via the Synapse Model ($\mathbf{a}^t$)

The retrieved input glimpse $\mathbf{o}^t$ is concatenated with the current post-activation vector $\mathbf{z}^t$ and passed through a shared **Synapse Model** $f_{\theta_{\text{syn}}}$ (typically a shallow MLP or U-Net-like mixer with layer normalization and dropout) to produce the new scalar pre-activation vector $\mathbf{a}^t \in \mathbb{R}^D$:

$$\mathbf{a}^t = f_{\theta_{\text{syn}}}\left(\begin{bmatrix} \mathbf{z}^t \,;\, \mathbf{o}^t \end{bmatrix}\right)$$

---

#### Step 5: Update Pre-Activation FIFO Buffer & Run Private NLMs ($\mathbf{z}^{t+1}$)

The new pre-activation vector $\mathbf{a}^t$ is shifted into the fixed-length sliding history buffer $\mathbf{A}^t \in \mathbb{R}^{D \times M}$ (dropping the oldest entry at $t - M$):

$$\mathbf{A}^{t+1} = \begin{bmatrix} \mathbf{a}^{t-M+1} & \cdots & \mathbf{a}^{t-1} & \mathbf{a}^t \end{bmatrix} \in \mathbb{R}^{D \times M}$$

Now, instead of applying a shared pointwise activation like $\text{GELU}(a_d^t)$, **each individual neuron $d \in \{1, \dots, D\}$ applies its own private MLP** $g_{\theta_d}: \mathbb{R}^M \to \mathbb{R}$ (with unique, unshared weights $\theta_d$) across its personal $M$-step pre-activation waveform:

$$z_d^{t+1} = g_{\theta_d}\left(\mathbf{A}_d^{t+1}\right) \qquad \forall d \in \{1, \dots, D\}$$

This produces the updated post-activation vector $\mathbf{z}^{t+1}$, completing the recurrent loop for tick $t+1$.

---

#### Step 6: Project Output Logits & Compute Adaptive Loss ($\mathbf{y}^t$)

Simultaneously at every tick $t$, the output synchronization vector $\mathbf{S}_{\text{out}}^t$ is linearly projected to produce a candidate prediction $\mathbf{y}^t \in \mathbb{R}^C$:

$$\mathbf{y}^t = W_{\text{out}} \, \mathbf{S}_{\text{out}}^t$$

During training, the CTM computes the cross-entropy loss $\mathcal{L}^t = \text{CrossEntropy}(\mathbf{y}^t, \mathbf{y}_{\text{true}})$ and normalized prediction certainty $\mathcal{C}^t$ at every tick:

$$\mathcal{C}^t = 1 - \frac{H(\mathbf{y}^t)}{\log C} = 1 + \frac{1}{\log C} \sum_{c=1}^{C} p_c^t \log p_c^t$$

Rather than supervising only the final tick $T$ (which would force fixed-time computation), the CTM dynamically selects two data-dependent ticks per sample—the tick of **minimum loss** ($t_1$) and the tick of **maximum certainty** ($t_2$):

$$t_1 = \arg\min_{t \in \{1 \dots T\}} \mathcal{L}^t, \qquad t_2 = \arg\max_{t \in \{1 \dots T\}} \mathcal{C}^t$$

$$\mathcal{L}_{\text{final}} = \frac{\mathcal{L}^{t_1} + \mathcal{L}^{t_2}}{2}$$

Because $t_1$ and $t_2$ are chosen dynamically per input without any halting penalty, easy inputs reach peak certainty $\mathcal{C}^t$ in early ticks while complex inputs continue evolving across later ticks.

---

### Summary of Data Flow in One Tick

```text
[z^t] ──► Append to history Z^t ──► Decayed Inner Product ──► Synchronization Matrix S^t
                                                                     │             │
                                                        (S_action^t) │             │ (S_out^t)
                                                                     ▼             ▼
                                                           Query q^t = W_in S   Logits y^t = W_out S
                                                                     │
                                                    Cross-Attention(q^t, K, V)
                                                                     │
                                                             Observation o^t
                                                                     │
[z^t] + [o^t] ──► Synapse Model f_θ_syn ──► Pre-activation a^t ──► FIFO Buffer A^{t+1} (length M)
                                                                           │
                                                             Private Neuron MLPs g_{θ_d}(A_d)
                                                                           │
                                                                           ▼
                                                                        [z^{t+1}]

```
