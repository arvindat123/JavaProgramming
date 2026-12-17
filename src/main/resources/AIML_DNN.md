
# **Deep Neural Network – Complete Solution**

## **(a) Draw the architecture of the network**

The given Python code creates a neural network with **3 layers: 2 hidden layers and 1 output layer**.

- Input layer: 30 input features.
- First hidden layer: 64 neurons with ReLU activation.
- Second hidden layer: 32 neurons with ReLU activation.
- Output layer: 1 neuron with Sigmoid activation.

**Neural Network Architecture**

**Input Layer**

# **30 Features**

X₁, X₂, X₃, ... X₃₀

**Hidden Layer 1**

# **64 Neurons**

ReLU Activation

**Hidden Layer 2**

# **32 Neurons**

ReLU Activation

**Output Layer**

# **1 Neuron**

Sigmoid Activation

Output: probability between 0 and 1

## **(b) Nature of the problem being solved**

Answer: Binary Classification

The model solves a **binary classification problem**.

**Reason:**

1. The output layer contains only one neuron.
2. The activation function is Sigmoid.
3. Sigmoid produces a value between 0 and 1.
4. The loss function is Binary Cross-Entropy.

For example, the model can classify:

- 0 = House is not sold.
- 1 = House is sold.

The model predicts which of two classes an input belongs to.

## **(c) Why is Sigmoid used instead of ReLU or Softmax?**

### **Why Sigmoid?**

The Sigmoid activation function converts the output into a probability between 0 and 1.

\\[ \boxed{\sigma(z)=\frac{1}{1+e^{-z}}} \\]

For example:

- Output = 0.2 → 20% probability of class 1.
- Output = 0.7 → 70% probability of class 1.
- Output = 0.9 → 90% probability of class 1.

**Why not ReLU?**

ReLU is:

\\[ ReLU(z)=\max(0,z) \\]

- It produces values from 0 to infinity.
- It does not restrict output to a probability between 0 and 1.
- Therefore, it is not suitable for a standard binary classification output.

**Why not Softmax?**

Softmax is generally used for multi-class classification.

It calculates probabilities for multiple classes, and all probabilities sum to 1.

### **When would you replace Sigmoid with Softmax?**

Replace Sigmoid with Softmax when the problem has **more than two mutually exclusive classes**.

Example: Classifying an image into:

- Cat
- Dog
- Horse

The output layer would contain 3 neurons, one for each class, using Softmax activation.

| Problem                    | Output neurons    | Activation |
| -------------------------- | ----------------- | ---------- |
| Binary classification      | 1                 | Sigmoid    |
| Multi-class classification | Number of classes | Softmax    |

## **(d) Calculate the number of trainable parameters**

**Important formula:**

\\[ \boxed{\text{Parameters}=(Inputs\times Neurons)+Biases} \\]

Each neuron has one bias.

### **Layer 1: First hidden layer**

Given:

- Input neurons = 30
- Hidden neurons = 64

Weights:

\\[ 30\times64=1920 \\]

Biases:

\\[ 64 \\]

Total:

\\[ 1920+64=\boxed{1984} \\]

### **Layer 2: Second hidden layer**

Given:

- Input neurons = 64
- Hidden neurons = 32

Weights:

\\[ 64\times32=2048 \\]

Biases:

\\[ 32 \\]

Total:

\\[ 2048+32=\boxed{2080} \\]

### **Layer 3: Output layer**

Given:

- Input neurons = 32
- Output neurons = 1

Weights:

\\[ 32\times1=32 \\]

Biases:

\\[ 1 \\]

Total:

\\[ 32+1=\boxed{33} \\]

### **Final parameter calculation**

| Layer          | Weights   | Biases | Total parameters |
| -------------- | --------- | ------ | ---------------- |
| Hidden Layer 1 | 1,920     | 64     | 1,984            |
| Hidden Layer 2 | 2,048     | 32     | 2,080            |
| Output Layer   | 32        | 1      | 33               |
| **Total**      | **4,000** | **97** | **4,097**        |

Final Answer

\\[ \boxed{\text{Total trainable parameters}=4097} \\]

## **(e) Why is Binary Cross-Entropy chosen as the loss function?**

Binary Cross-Entropy (BCE) is used because this is a binary classification problem.

It measures the difference between the actual class label and the predicted probability.

The formula is:

\\[ \boxed{ L=-[y\log(p)+(1-y)\log(1-p)] } \\]

Where:

- \\(y\\) = Actual label (0 or 1).
- \\(p\\) = Predicted probability.

**Example:**

Suppose:

- Actual label = 1.
- Predicted probability = 0.8.

Then:

\\[ L=-[1\log(0.8)+0\log(0.2)] \\]

\\[ L=-\log(0.8) \\]

\\[ \boxed{L\approx0.2231} \\]

A lower loss indicates a better prediction.

**Advantages of Binary Cross-Entropy:**

1. Suitable for binary classification.
2. Works well with Sigmoid activation.
3. Penalizes incorrect predictions.
4. Encourages the model to produce accurate probabilities.

## **(f) What does an epoch represent?**

An **epoch** means one complete pass through the entire training dataset.

In the given code:

```
model.fit(X_train, y_train, epochs=20, batch_size=16)
```

- `epochs=20` means the model processes the entire training dataset 20 times.
- `batch_size=16` means the model processes 16 training samples at a time before performing a weight update.

**Example:**

Suppose the training dataset contains 160 samples.

\\[ \text{Batches per epoch}=\frac{160}{16}=10 \\]

Therefore:

- 1 epoch = 10 batches.
- 20 epochs = 200 batches.
- The model performs approximately 200 weight updates.

## **(g) Model outputs a prediction value of 0.73. Explain the inference.**

The model output is:

\\[ p=0.73 \\]

Since Sigmoid is used, the output represents the predicted probability of class 1.

\\[ 0.73\times100=73\\% \\]

Therefore:

- Probability of class 1 = 73%.
- Probability of class 0 = 27%.

Using the standard classification threshold of 0.5:

\\[ 0.73>0.5 \\]

Predicted Class: 1

**Conclusion:** The model predicts that the given instance belongs to class 1, with a predicted probability of 73%.

## **Quick revision – All answers**

| Part | Answer                                                                                 |
| ---- | -------------------------------------------------------------------------------------- |
| (a)  | 30 → 64 (ReLU) → 32 (ReLU) → 1 (Sigmoid)                                               |
| (b)  | Binary Classification                                                                  |
| (c)  | Sigmoid gives probability; Softmax is used for mutually exclusive multi-class problems |
| (d)  | **4,097 trainable parameters**                                                         |
| (e)  | Binary Cross-Entropy measures binary prediction error                                  |
| (f)  | One epoch = one complete pass through training data                                    |
| (g)  | 0.73 = 73% probability of class 1; predicted class = 1                                 |

**Exam tip:** Remember these three important combinations:

- Binary classification → 1 output neuron + Sigmoid + Binary Cross-Entropy.
- Multi-class classification → Multiple output neurons + Softmax + Categorical Cross-Entropy.
- Regression → Usually linear output activation + Mean Squared Error (MSE).
