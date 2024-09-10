Welcome to the Lua-LOVE2d-v11.5-1-Hidden-Layer-Infinite-Nodes-Nueral-Network wiki!

# Neural Network in Lua (LÖVE 2D) - Wiki

Welcome to the documentation for the neural network implementation in Lua using the LÖVE 2D framework! This wiki is designed to help intermediate programmers understand the structure of the neural network and guide those with less experience in coding.

## Table of Contents

- [Overview](#overview)
- [Key Concepts](#key-concepts)
  - [Neural Networks](#neural-networks)
  - [Feedforward Process](#feedforward-process)
  - [Training with Backpropagation](#training-with-backpropagation)
- [Code Breakdown](#code-breakdown)
  - [Neural Network Class](#neural-network-class)
  - [Feedforward Function](#feedforward-function)
  - [Training Function](#training-function)
  - [Visualization](#visualization)
- [Running the Code](#running-the-code)
- [FAQ](#faq)

---

## Overview

This project implements a simple neural network in Lua using the LÖVE 2D framework. The network is capable of learning through training and visualizing the connections between neurons. It supports a dynamic number of input, hidden, and output nodes.

---

## Key Concepts

### Neural Networks

A **neural network** is a computational model inspired by the brain. It consists of layers:
- **Input Layer**: Takes the input data.
- **Hidden Layer(s)**: Performs computations to process the data.
- **Output Layer**: Produces the result based on the hidden layers.

The network "learns" by adjusting its weights (connections between neurons) and biases (individual neuron adjustments) to minimize errors during training.

### Feedforward Process

The feedforward process is when the neural network processes input data and passes it forward through the layers to generate an output. In this code, the output is calculated by applying an activation function (Sigmoid) to the weighted sum of inputs.

### Training with Backpropagation

Training involves adjusting weights based on how wrong the network's prediction was. This is done using a technique called **backpropagation**, where the error is propagated backward through the network, and weights are updated to reduce future errors.

---

## Code Breakdown

### Neural Network Class

The `layerRectStartY` class defines the neural network structure, initializing the weights and biases. Here's a breakdown:
- `nn.inputNodes`, `nn.hiddenNodes`, and `nn.outputNodes` define the number of nodes in each layer.
- `nn.weightsInputHidden` stores weights between the input and hidden layers.
- `nn.weightsHiddenOutput` stores weights between the hidden and output layers.
- `nn.biasHidden` and `nn.biasOutput` handle the bias for each layer.

#### Code Snippet
```lua
nn.weightsInputHidden[i][j] = love.math.random() * 2 - 1
```
This line randomly initializes the weights between input and hidden layers.

### Feedforward Function

The `feedforward` function is where the network processes input data. It multiplies the inputs by their weights, adds the biases, and passes the result through the activation function.

#### Key Parts:
- **Input to Hidden Layer Calculation**: Calculates the value of each hidden node.
- **Hidden to Output Calculation**: Generates the output of the network.

### Training Function

The `train` function allows the network to learn from data by adjusting weights and biases using backpropagation. It computes the error (difference between the actual and expected output) and updates weights to minimize this error.

#### Key Parts:
- **Error Calculation**: Determines how far the network's prediction is from the target.
- **Weight Adjustment**: Updates the weights based on the gradient of the error.

### Visualization

The network visually displays its connections and activations using the `love.draw` function. Weights are color-coded, with thickness representing their magnitude. The network also shows node activations, allowing real-time monitoring of learning progress.

---

## Running the Code

### Prerequisites
1. Install the [LÖVE 2D](https://love2d.org/) framework.
2. Clone the repository containing this code.

### Steps
1. Open the project folder in a terminal.
2. Run the project with LÖVE by typing `love .`.

This will open a window displaying the neural network, its nodes, and connections. If training is enabled, you'll also see the network learning over time.

---

## FAQ

### 1. How do I change the number of nodes in the network?

You can modify the `inputNodes`, `hiddenNodes`, and `outputNodes` variables in the `love.load()` function to adjust the structure of the network.

### 2. How does the network learn?

The network learns by comparing its output with the expected result (target) and adjusting its weights to minimize the error using backpropagation.

### 3. What is the Sigmoid function used for?

The **Sigmoid** function compresses the output of a neuron to a value between 0 and 1, which helps in training the network.

---

This concludes the basic introduction to this neural network implementation. You can explore the code to add more layers or change the training process!
