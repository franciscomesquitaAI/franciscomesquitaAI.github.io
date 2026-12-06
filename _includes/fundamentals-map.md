---
markmap:
  colorFreezeLevel: 2
  initialExpandLevel: 3
  maxWidth: 300
  duration: 300
---

# AI Fundamentals

## Classical AI Algorithms

### Search & Planning
- DFS, BFS
- A*, heuristic evaluation
- State representation & transition functions

### Knowledge Representation & Reasoning
- Rule-based systems: rules, facts, inference engine
- First-order logic: predicates, inference functions
- Semantic networks / ontologies: nodes, edges, reasoning

### Probabilistic Models
- Bayesian networks: CPTs, inference
- Hidden Markov Models: forward-backward, Viterbi
- Markov Decision Processes: state, action, reward

## Machine Learning Core Components

### Data Processing Functions
- Feature extraction & normalization
- One-hot encoding, embeddings
- Data augmentation functions
- Batching, shuffling

### Model Components
- Layers: dense, convolutional, recurrent
- Weights, biases, parameters
- Forward pass: per-layer computation

### Loss Functions
- MSE, cross-entropy, hinge, KL divergence
- Custom loss implementations

### Training Functions
- Backpropagation: gradient per layer
- Weight updates: SGD, Adam, AdamW, RMSProp

### Regularization & Stabilization
- Dropout
- Batch / Layer normalization
- Weight decay

### Evaluation Functions
- Accuracy, precision, recall, F1
- Confusion matrix
- ROC-AUC

## Deep Learning Layer Granularity

### Neuron & Layer Functions
- Activation: ReLU, sigmoid, tanh, softmax
- Dense computation: input × weights + bias

### Convolutional Layers
- Filter/kernel application
- Stride, padding
- Pooling: max pooling, average pooling
- Feature map computation

### Recurrent Layers
- Hidden state update
- LSTM gates: forget, input, output
- GRU computations

### Transformer Layer Functions
- Attention: query, key, value computation
- Multi-head attention: split, concat, project
- Residual connections, LayerNorm
- Feedforward sublayer computation
- Masking: causal masks

## Representation Learning

### Autoencoders
- Encoder, bottleneck, decoder
- Reconstruction loss
- Denoising autoencoders

### Variational Autoencoders
- Latent distributions
- Reparameterization trick
- ELBO: reconstruction + KL term

### Word Embeddings
- word2vec: skip-gram, CBOW
- Negative sampling
- GloVe

### Contrastive Learning
- Positive & negative pairs
- InfoNCE loss
- SimCLR, CLIP

## Modern AI / Generative Models

### Training Pipelines
- Mini-batch computation
- Gradient accumulation
- Learning rate schedules
- Gradient clipping

### Generative Models
- GAN: generator/discriminator update
- Diffusion: forward & reverse processes

### Vision Transformers
- Patch embeddings
- Class token & position embeddings
- ViT vs. CNN inductive biases

### Reinforcement Learning
- Q-table update
- Policy gradient
- Advantage estimation
- Reward shaping

## AI System Functions

### Hardware & Parallelism
- GPU / TPU tensor operations
- Mixed precision computation
- Memory optimization for tensors
- Distributed training: data, tensor & pipeline parallelism
- Gradient synchronization

### Debugging & Visualization
- TensorBoard metrics
- Gradient flow visualization
- Activation heatmaps

## Language Models & LLM Internals

### Tokenization & Embeddings
- Subword tokenization: BPE, WordPiece
- Vocabulary lookup, token embeddings
- Positional encodings
- Contextualization per transformer layer

### Architecture Variants
- Decoder-only stacks
- Mixture of Experts: router, expert layers, load balancing

### Training Objective & Scale
- Next-token prediction from logits
- Scaling laws: parameters, data, compute
- Compute-optimal training (Chinchilla)

### Inference & Decoding Functions
- Sampling: greedy, beam search, top-k, top-p
- Temperature scaling
- Attention cache & memory management

### Fine-tuning & Adaptation
- Instruction tuning
- RLHF: reward model, policy update
- LoRA / PEFT: parameter-efficient tuning

### Evaluation & Safety
- Perplexity computation
- Benchmarking
- Bias, toxicity, alignment

### Retrieval & Agents
- RAG: embeddings, vector search, context injection
- Tool use & function calling
- Agent loops: plan, act, observe

### Interpretability
- Probing & attention patterns
- Features & superposition
- Sparse autoencoders
- Circuits & attribution graphs
