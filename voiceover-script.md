# Voice-over script — Follow the Signal

Approx. 7–8 minutes including the interactive pause points. The browser version reads this text using the viewer’s system voice; use this script for a consistent recorded voice-over.

## Scene 01 — The network is a function

A neural network is not a tiny brain. It is a parameterized function. Its architecture specifies how numbers flow from inputs to outputs; learning changes weights and biases so a chosen objective becomes smaller on training examples. We will trace one small classifier all the way through. Then we will see what changes when the input is an image, a sequence, or synthetic data.

## Scene 02 — One neuron, by hand

Start with a single unit. The input vector is one and two. The weight vector is one half and one quarter. The bias is zero. Multiply component by component: one times one half is one half; two times one quarter is also one half. Add them and the bias. The pre-activation z is one. This operation is affine: the weights scale inputs, and the bias shifts the result.

## Scene 03 — Activation bends the map

Now stack two hidden units. For the same input, the first pre-activation is one; the second is negative one half. ReLU, the maximum of zero and z, produces hidden activations one and zero. An output unit combines them with weights two and one and bias negative one, giving logit one. The sigmoid maps that logit to point seven three one. The network now makes a nonlinear decision because the hidden layer bends the representation.

## Scene 04 — Loss sends an error signal

A prediction is not yet a learning signal. Define the loss. For a positive example, binary cross-entropy is negative log of the probability assigned to the true class. Negative log of point seven three one one is point three one three three. Backpropagation then uses the chain rule to compute how each parameter affected this loss. For sigmoid with binary cross-entropy, the derivative at the output logit simplifies to p minus y, here negative point two six eight nine. Backprop computes gradients; an optimizer decides the update.

## Scene 05 — A small step changes the model

Gradient descent updates parameters by subtracting learning rate times gradient. With a learning rate of one tenth, the first hidden weights become point five five three eight and point three five seven six; its bias becomes point zero five three eight. The output weight becomes two point zero two six nine, and its bias becomes negative point nine seven three one. After updating all parameters simultaneously and doing another forward pass on this same example, the logit is one point seven zero eight one, probability point eight four six six, and loss point one six six five. This shows one training step on one example; it does not establish generalization.

## Scene 06 — CNNs reuse a local filter

A convolutional network uses local receptive fields and shared filters. Take a three by three image with rows one one zero, one one zero, and zero zero zero. Slide the two by two filter one negative one on the first row and one negative one on the second. The top-right patch gives one plus zero plus one plus zero, which equals two. Sliding at all four locations yields feature map zero two, zero one. The weights are reused, so the same pattern can be detected at different locations. This is equivariance, not perfect invariance.

## Scene 07 — RNNs carry a state

A recurrent neural network adds a state that passes information across a sequence. At each step, h t equals tanh of W x times the current input plus W h times the previous state plus bias. In a scalar example, start from zero. Let W x be two, W h one half, and the first input one. The first state is tanh of two, about point nine six four. The next input is zero, so the second state is tanh of one half times point nine six four, about point four four seven. It carries a useful summary, not the full history. LSTM gates help control retention, but do not guarantee perfect long-range memory.

## Scene 08 — GANs learn through a game

A generative adversarial network trains two models against one another. The discriminator receives real examples and generated samples and learns to distinguish them. The generator maps random noise z to a sample and learns through the discriminator's gradients to make that sample more likely to be classified as real. Training alternates updates to D and G. The original objective is a minimax game. In practice, optimization can oscillate, and the generator can collapse onto a narrow set of outputs. Realistic-looking samples alone do not establish diversity, privacy, or utility.

## Scene 09 — Architecture is a design bet

The older architectures are not simply obsolete. CNNs remain useful when local spatial patterns are a good prior. RNNs can process streams incrementally. Transformers use attention to mix token representations, with sequence-length and memory costs to consider. Diffusion models train a denoising process and often sample iteratively. State-space models explore structured state updates and efficiency trade-offs. Architecture is one choice among data, objective, compute, latency, and evaluation. Pick for the constraints and test on the task.

## Scene 10 — A good sample isn't a safe system

Generative models can support simulation, accessibility, and creative work. They can also enable impersonation, non-consensual use of likeness, privacy leakage, and false evidence. Synthetic data is not automatically private. Provenance tools can record a content history, but credentials do not establish that a claim in the media is true. A graduate-level habit is to ask what data and objective shaped the model, which evaluation supports the claim, how the system changes under distribution shift, and who bears the cost of failure. Derive the operation, implement it, test it, and communicate its limits.
