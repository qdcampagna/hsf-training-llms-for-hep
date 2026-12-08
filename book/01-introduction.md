# Introduction

```{admonition} Learning Objectives
- Understand the basics of how an LLM works
- Learn the capabilities and limitations of LLMs
- Develop guidelines for the responsible usage of AI
```

Large Language Models (LLMs) are powerful AI tools that have the ability to
greatly enhance physics research. Built on deep neural networks, LLMs are
next-word prediction algorithms. Despite this rather limited design purpose,
LLMs have proven to be incredibly versatile in their application to other tasks.

In order to make effective use of these tools, we first need to understand how they work.

## How Does an LLM Work?

### Tokens and Tokenization

LLMs at their core are advanced deep neural network (NN) models. These NNs are trained for 
natural language processing (NLP), or the ingestion, interpretation, and generation of human
language. In order for it to be processed, text first needs to be converted into a format readable
by the NN. Typically, this involves breaking the text into individual chunks called tokens. This 
procedure is known as tokenization. There are many different methods of tokenization,  but a common 
method is to tokenize at the word or sub-word level.

![An example of tokenization. Image from [Medium](https://medium.com/@olga.pilawka/how-ai-understands-language-the-parts-we-know-and-the-parts-that-are-still-mysterious-4210435f1a89)](fig/tokenization.png)

Each token is assigned a vector, known as its embedding. The dimension of the vector is a parameter of
the embedding model, and each dimension represents a feature of the training data. The embedding vector 
can therefore be thought of as a representation of the "meaning" of the token in the context of the training 
dataset. A successful embedding model has the feature that words which are semantically similar will have 
similar embedding vectors. For example, one would expect that "proton" and "nucleus" would have similar embedding
vectors, while "elephant" would have a very different embedding vector.

![An simple graphical depiction of embedding vectors.](fig/embedding_vectors.svg)

Tokens are used at many stages of an LLM process. Primarily, they are used in the processing of the input text, 
the generation of the output text, and certain "reasoning steps" that are used to process particularly complex
tasks. Many subscription-based models for commercial LLMs charge by token usage, so it is important to be aware of 
token efficiency in your LLM applications. 

### Transformers

The main distinction between LLMs and other NNs that leads to their powerful NLP capabilities is the use of the 
transformer architecture. A generic transformer consists of an encoder, which processes input text into a series 
of embedding vectors, and a decoder, which takes the embedding vectors and generates the output. Both the encoder 
and decoder have a self-attention mechanism, which allow them to weigh the relationship between different words in 
sequence. This is critical to a transformer's ability to generate accurate and relevant text, as it allows it to 
capture contextual information about words that are far from each other in the sequence. An example of a transformer 
being used in a translation task is shown here.

![A transformer translating the sentence "This is an example" into German. Gif from [hivenet](https://www.hivenet.com/post/simplifying-transformer-architecture-a-beginners-guide-to-understanding-ai-magic)](fig/transformer.gif)

Self-attention works by calculating so-called "attention scores" between the embedding vectors of the input tokens.
These are found by taking the dot product of the embedding vector of each token with that of every other token, which 
forms a weight matrix. The weights for each token are normalized to 1. This is normally done using the softmax function,
which is optimized to handle extreme values. The embedding vectors of input tokens are then multiplied by the normalized
weight matrix, which generates an attention score vector for each token, which encodes the influence of all other tokens
on it in the input. Going by our example, you would expect that "This" would be heavily influenced by "example", since
"example" is the object to which "This" is referring.

### Text Generation

### Building the Model

Building an LLM happens in stages. First, it is trained on a massive, unlabeled dataset of
text. This dataset must be diverse enough to allow the model to pick up things like syntax,
semantics, and other grammatical structures of the language. 

The model extracts weights relating the tokens to each other from the dataset. At
this stage, the LLM has text completion capabilities, as well as the ability to perform new
tasks based on only a few examples. This pre-trained LLM is known as a foundation model.

Once you have a foundation model, it can be fine-tuned to perform more specific roles. This
is done with labeled data, and comes in many different forms, such as instruction
fine-tuning and classification fine-tuning.

### From Model to Tool