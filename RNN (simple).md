
# 🧠 Simple Recurrent Neural Networks (Simple RNN)

## Introduction

Recurrent Neural Networks (RNNs) are a class of artificial neural networks specifically designed to process sequential data. Unlike traditional Feedforward Neural Networks where each input is processed independently, RNNs possess an internal "memory" that allows them to retain information from previous time steps and use it to inform the processing of the current time step. The Simple RNN is the most basic form of these networks.

## 💡 Core Idea

Imagine reading a sentence. To understand the meaning of the current word, you need to remember the preceding words. RNNs do exactly this; they propagate contextual information from past inputs to future inputs by maintaining a "hidden state" or "memory."

## 🏗️ Simple RNN Architecture

A Simple RNN can be thought of as a loop that, at each time step, receives an input, updates its hidden state, and optionally produces an output.

### 🔄 Unrolling

To better understand, an RNN is often "unrolled." In this view, the network has a copy of itself for each time step, receiving the input and the hidden state from the previous time step:

```
Input: x_t-1  -> [RNN Cell] -> h_t-1
Input: x_t    -> [RNN Cell] -> h_t
Input: x_t+1  -> [RNN Cell] -> h_t+1
```

**Key Components:**

1.  **Input `x_t`**: The input data at time step `t`. (e.g., a word in a sentence).
2.  **Hidden State `h_t`**: The network's "memory" at time step `t`. This state encapsulates information from previous inputs.
3.  **Output `o_t`**: The network's output at time step `t`. (Optional; an output might be generated at each step, or only at the final step).

### 📐 Mathematical Formulation

At each time step `t`:

1.  **Compute the new hidden state `h_t`:**
    $$h_t = \text{tanh}(W_{hh} h_{t-1} + W_{xh} x_t + b_h)$$
    *   $W_{hh}$: Weight matrix connecting the previous hidden state ($h_{t-1}$) to the current hidden state ($h_t$).
    *   $W_{xh}$: Weight matrix connecting the current input ($x_t$) to the current hidden state ($h_t$).
    *   $b_h$: Bias vector for the hidden state.
    *   $\text{tanh}$: The activation function (typically tanh or ReLU). This introduces non-linearity into the network.

2.  **Compute the output `o_t` (optional):**
    $$o_t = W_{ho} h_t + b_o$$
    *   $W_{ho}$: Weight matrix connecting the current hidden state ($h_t$) to the current output ($o_t$).
    *   $b_o$: Bias vector for the output.
    *   An activation function (like softmax for classification) might also be applied to the output.

**Important Notes:**

*   **Weight Sharing:** The weight matrices ($W_{hh}, W_{xh}, W_{ho}$) and bias vectors ($b_h, b_o$) are **shared** across all time steps. This property enables the network to learn temporal patterns regardless of where they appear in the sequence.
*   **Initial Hidden State ($h_0$):** Typically initialized with a vector of zeros.

## 🎯 Applications

Simple RNNs have been used for various sequential tasks, including:

*   **Language Modeling:** Predicting the next word in a sequence.
*   **Speech Recognition:** Converting audio signals into text.
*   **Machine Translation:** Translating text from one language to another.
*   **Text Generation:** Creating new text sequences.

## 📉 Limitations of Simple RNNs

Despite their innovation, Simple RNNs have limitations that led to the development of more advanced architectures:

1.  **Vanishing Gradient Problem:**
    *   During backpropagation through time (BPTT) to update weights, gradients can shrink rapidly (converge to zero) over long sequences.
    *   This problem makes it difficult for RNNs to learn long-term dependencies; information from very distant time steps struggles to influence the current time step.

2.  **Exploding Gradient Problem:**
    *   Conversely, gradients can grow very large, leading to unstable updates and training divergence. (This is often mitigated using techniques like "gradient clipping").

3.  **Limited Memory Capacity:**
    *   The hidden state of a Simple RNN is a fixed-size vector and cannot store an infinite amount of information. With increasing sequence length, older information might be "overwritten" and forgotten.


I hope this explanation is clear and comprehensive! Let me know if you have any further questions.
