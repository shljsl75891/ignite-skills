# Neural networks: how a machine computes

## What does GPT mean?

| Letter | Word        | Meaning                                           |
| ------ | ----------- | ------------------------------------------------- |
| G      | Generative  | It makes new content                              |
| P      | Pre-trained | It learns from large datasets before we use it    |
| T      | Transformer | A neural network that uses attention on sequences |

The Transformer comes from a 2017 Google Brain paper, [Attention Is All You Need](https://arxiv.org/abs/1706.03762). Before this paper, we used CNNs, RNNs and LSTMs for sequences.

Gemini, Claude, Grok, LLaMA, Mistral and Falcon are all generative, pre-trained transformers. But "GPT" is also the name of the OpenAI model family. OpenAI sells ChatGPT, so many people think that "GPT" means only ChatGPT.

## Attention in a transformer

- _**Attention**_: each token collects information from other tokens. A more relevant token adds more.
- _**Self-attention**_: attention between the tokens of the same sequence

![Transformer layers and multi-head attention inside an LLM](/assets/2026-12-25-19-43-10.png)

> [!NOTE]
> An LLM has many transformer layers in a sequence, not inside each other. For example, the largest GPT-3 model has 96 layers.

## How does an LLM predict the next token?

We give the model "The pizza is ready to". The model gives a probability to each possible next token. Then it selects one token, here "eat". It adds "eat" to the input and runs again. It stops when it selects an end-of-text token or reaches a length limit. This is the _**autoregressive loop**_.

![Autoregressive loop on the pizza sentence](/assets/2026-12-25-20-00-51.png)

> [!CAUTION]
> The model does not always select the most probable token. With sampling, it can select a different token, so the same prompt can give different answers. The **temperature** setting controls how often this occurs.

The diagram below shows the path of one run. Its input is "How to predict".

![LLM architecture from tokens to next-token probabilities](/assets/2026-12-25-20-03-34.png)

The numbers on the right are token IDs, not probabilities. The bars show the probabilities. "tokens" is the most probable next token.

### One run, step by step

We follow "The pizza is ready to" through one run. The numbers are examples only.

**1. Tokens.** The model splits the text into 5 tokens: `The` `pizza` `is` `ready` `to`.

**2. Embedding + position.** Each token becomes a vector. The vector also records the position of the token. `pizza` is the second token: `[0.2, -0.5, 0.7, ...]`. At this point, `to` has no information about `pizza`.

**3. Transformer layers.** Each layer changes each vector in two steps. We look at the last token, `to`:

- **Attention: collect.** Tokens **interact**. `to` gives an attention weight to itself and to each token before it:

  | The  | pizza | is   | ready | to   |
  | ---- | ----- | ---- | ----- | ---- |
  | 0.05 | 0.40  | 0.05 | 0.35  | 0.15 |

  Attention uses these weights to mix the information of the tokens. Each word below means the Value vector of that token (see Query, Key and Value). The result is the **new context**:

  ```txt
  new context = 0.05 × The + 0.40 × pizza + 0.05 × is + 0.35 × ready + 0.15 × to
  ```

  Then the layer adds the new context to the old vector of `to`. In the architecture diagram above, this is the first ⊕ after the attention box:

  ```txt
  to (before)   = [0.1,  0.4, -0.2, ...]
  + new context = [0.5, -0.3,  0.7, ...]
  to (after)    = [0.6,  0.1,  0.5, ...]
  ```

- **Feed-forward network (FFN): process.** The model processes each token **independently**. The FFN changes the vector of `to` and does not look at the other tokens. The layer adds this result to the vector too.

The next layer starts with these new vectors.

**4. Linear.** We use only the vector of `to` from the last layer. The linear layer gives a raw score, the **logit**, to each token in the vocabulary of the LLM's tokenizer. This vocabulary is the full list of tokens that the model knows, not only the tokens in our prompt. A logit can be any number, including a negative number. It has meaning only when we compare it with the other logits.

**5. Softmax.** Softmax changes the logits into **probabilities**. Each one is between 0 and 1, and together they add up to 1:

| Token      | Logit | Probability |
| ---------- | ----- | ----------- |
| eat        | 3.0   | 0.70        |
| serve      | 1.46  | 0.15        |
| deliver    | 1.05  | 0.10        |
| all others | -     | 0.05        |

**6. Next token.** The model selects `eat`, and the loop starts again. Each step is only maths, such as matrix multiplication, vector addition, mean, variance, standard deviation, softmax etc.

> [!TIP]
> We can see each step of a transformer in 3D with this [LLM Visualization](https://bbycroft.net/llm).

## Inside a transformer layer

![Causal mask, Query-Key-Value, multi-head attention and FFN](/assets/2026-12-25-19-46-22.png)

### Layer normalization (LayerNorm)

LayerNorm keeps a deep network stable. It sets the numbers of each token to a stable scale (mean 0, variance 1), so they do not become too large or too small: `[22, 36, 14, 56] => [-0.63, 0.25, -1.13, 1.51]`. Then it applies a learned scale and shift. In GPT-style models, it runs before attention, before the FFN and before the final linear layer.

### Causal self-attention

"Causal" means that a token cannot look at later tokens.

### Query, Key and Value

Each token makes three vectors. The model learns the weights for these vectors in training. Think of a search in a filing cabinet:

| Vector | In the cabinet            | Question it answers        |
| ------ | ------------------------- | -------------------------- |
| Query  | The note with our search  | What do I look for?        |
| Key    | The label on each folder  | What is this folder about? |
| Value  | The content of the folder | What information do I get? |

Example: "I went to the bank to deposit money". We look at the token `money`:

1. We compare the Query of `money` with the Key of each token that it can see.
2. The Keys of `bank` and `deposit` match well. Softmax changes the scores into attention weights, so these two get high weights.
3. `money` collects the Values by weight, mostly from `bank` and `deposit`. Its vector now has the context of a financial bank.

The reverse does not occur: `bank` gets no context from `money`, because `money` comes later.

### Multi-head attention

One word can relate to other words in many ways. With many attention heads, the model sees each token from different perspectives and gets a **deeper meaning** of it. The heads run in parallel, and each head has its own Query, Key and Value vectors. For example, one head can learn grammar. Another head can link a word to the thing that it refers to. The model concatenates their outputs and sends the result through a linear layer.

### Feed-forward network (FFN)

The FFN is also called **MLP (Multi-Layer Perceptron)**. All tokens use the same small network. First, it expands the vector (often 4 times larger), so the network has more room to process the meaning. Then it applies an activation function. Last, it shrinks the vector to its original size.

Research suggests that the FFN stores many learned facts, for example that Paris is in France.

### Residual (skip) connection

A layer does not replace the information that a token already has. It calculates an **update** and adds it to the existing vector:

```txt
output = input + update
```

This occurs **two times in each layer**: after attention and after the FFN. These are the ⊕ signs in the architecture diagram. Thus, the earlier information is not thrown away, even after many layers.
