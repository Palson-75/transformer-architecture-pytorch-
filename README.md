# transformer-architecture-pytorch-
implemented the architecture of the transformer from "Attention is all you need " paper published by viswani and others 
Transformer Model from Scratch (PyTorch)

Description

This project is a custom implementation of the Transformer architecture using PyTorch, inspired by the “Attention Is All You Need” paper.
It includes Encoder, Decoder, Multi-Head Self-Attention, Positional Encoding, and Masking, built from scratch without using PyTorch’s built-in Transformer module.

This project is intended for learning and academic purposes, to understand how Transformers work internally.

Model Architecture

The implementation contains the following components:
Simple Multi-Head Attention
Transformer Block
Self-Attention
Layer Normalization
Feed-Forward Network
Residual Connections
Encoder
Token Embedding
Positional Embedding
Stacked Transformer Blocks
Decoder
Masked Self-Attention
Encoder-Decoder Attention
Output Projection Layer
Full Transformer Model
Source & Target Masking
Sequence-to-Sequence Output


Technologies Used

Python 
PyTorch 
Deep Learning
NLP (Sequence-to-Sequence Modeling)

How It Works (High Level)

Input tokens are converted into embeddings.
Positional embeddings are added to preserve sequence order.
Encoder processes the source sequence using self-attention.
Decoder uses:
Masked self-attention for target sequence
Encoder-decoder attention
Final output is projected to target vocabulary size.

Learning Outcomes

Understand multi-head attention mechanics
Learn how encoder-decoder attention works
Implement masking for padding and autoregressive decoding
Build a Transformer without high-level APIs
