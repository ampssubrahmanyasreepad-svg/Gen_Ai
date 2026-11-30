# Week 8 – Generative AI Programming Practical

## Implement Scaled Dot-Product Attention and Multi-Head Attention from Scratch Using PyTorch

### 1. Aim
To implement Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch and understand how attention weights are calculated and applied to input representations.

### 2. Technologies Used
- Python
- PyTorch
- Visual Studio Code
- PowerShell

### 3. Project Structure

    Week 8/
    │
    ├── main.py
    ├── requirements.txt
    └── README.md

### 4. Dependencies

The project uses the following Python library:

    torch

Install the dependency using:

    pip install -r requirements.txt

### 5. Implementation

The practical is divided into two major parts.

#### A. Scaled Dot-Product Attention

- Calculate the Query and Key transpose.
- Compute attention scores using matrix multiplication.
- Scale the scores using the square root of the key dimension.
- Apply a causal mask when required.
- Convert scores into attention weights using Softmax.
- Multiply attention weights with Value vectors.
- Return the attention output and weights.

#### B. Multi-Head Attention

- Create Query, Key and Value linear layers.
- Divide embeddings into multiple attention heads.
- Apply Scaled Dot-Product Attention independently to each head.
- Combine the attention heads.
- Apply the final linear projection.
- Return the final output and attention weights.

### 6. Execution Steps

Step 1: Open the Week 8 folder in Visual Studio Code.

Step 2: Open the terminal.

Step 3: Install dependencies:

    pip install -r requirements.txt

Step 4: Execute the Python program:

    python main.py

### 7. Expected Output

The program displays:

- Query, Key and Value tensor shapes.
- Scaled Dot-Product Attention weights.
- Scaled Dot-Product Attention output.
- Multi-Head Attention weights.
- Multi-Head Attention output.

Expected tensor shapes:

| Component | Shape |
|---|---|
| Query | (1, 3, 4) |
| Key | (1, 3, 4) |
| Value | (1, 3, 4) |
| Attention Output | (1, 3, 4) |
| Multi-Head Attention Weights | (1, 2, 3, 3) |
| Multi-Head Attention Output | (1, 3, 8) |

Note: Numerical tensor values may vary because random input values are generated.

### 8. Learning Outcomes

After completing this practical, we understand:

1. The working principle of Scaled Dot-Product Attention.
2. The importance of Query, Key and Value representations.
3. How Softmax generates attention weights.
4. How causal masking controls attention.
5. How Multi-Head Attention processes information through multiple attention heads.
6. How PyTorch implements tensor operations and neural network layers.

### 9. Conclusion

Successfully implemented Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch. The practical demonstrates how attention scores are calculated, converted into probabilities and used to generate attention outputs. These mechanisms are fundamental components of Transformer-based Generative AI models.