
Mechanism,Role in 2D Maze Solving,Effect on Inference-Time Generalization
Zero Positional Embeddings,"Forces cross-attention queries to navigate via local visual features rather than fixed (x,y) grid indices.",Makes the learned navigation policy completely resolution-invariant (transfers from 39×39 to 99×99).
Neuron-Level Models (NLMs),Tracks each neuron's rolling history buffer (M steps) to encode momentum and direction of travel.,Prevents the model from losing track of which way it was heading down long corridors.
Synchronization Matrix (St),Binds current spatial position with historical path context via decayed temporal inner products.,Maintains a coherent internal map across arbitrary tick counts without representational drift.
Iterative Re-Application,Resets the Start marker to the agent's current position after each 75-tick rollout.,Scales finite 100-step training horizons to arbitrarily long multi-hundred-step routes.
