# Comparative Robustness Analysis of Lightweight CNN Architectures

### Under Adversarial and Stochastic Perturbations

This project presents a systematic robustness evaluation of two
lightweight convolutional neural network architectures --- **ResNet-18**
and **MobileNetV2** --- under clean, adversarial, and stochastic
perturbation settings using the CIFAR-100 dataset.

------------------------------------------------------------------------

## 📖 Project Overview

Deep CNNs achieve high benchmark accuracy, but clean accuracy does not
guarantee robustness. This project evaluates:

-   Clean classification accuracy
-   Adversarial robustness (FGSM, PGD)
-   Stochastic robustness (Gaussian Noise)
-   Calibration stability using Expected Calibration Error (ECE)

------------------------------------------------------------------------

## 📊 Dataset

**CIFAR-100** - 60,000 RGB images - 100 classes - 50,000 training /
10,000 testing - Resized from 32×32 to 224×224 - ImageNet normalization
applied

------------------------------------------------------------------------

## 🏗 Models Evaluated

### 🔹 ResNet-18

-   Residual connections
-   Stable gradient flow
-   Improved feature propagation

### 🔹 MobileNetV2

-   Depthwise separable convolutions
-   Inverted residual blocks
-   Lightweight and efficient

Both models were fine-tuned for 20 epochs using pretrained ImageNet
weights.

------------------------------------------------------------------------

## ⚔ Adversarial Attacks

### FGSM

Single-step gradient-based white-box attack:

x_adv = x + ε · sign(∇x L(f(x), y))

Evaluated at ε ∈ {0.01, 0.03, 0.05}

### PGD

Iterative adversarial attack with projection:

x\_(t+1) = Π_Bε(x) (x_t + α · sign(∇x L))

-   5 steps
-   α = 0.01
-   ε ∈ {0.01, 0.03}

------------------------------------------------------------------------

## 🌫 Stochastic Corruption

Gaussian Noise added during inference:

x_noisy = x + N(0, σ²)

Evaluated at σ ∈ {0.01, 0.05, 0.1}

------------------------------------------------------------------------

## 📏 Calibration Metric

Expected Calibration Error (ECE) measures confidence reliability.

Lower ECE → Better calibrated model\
Higher ECE → Overconfident predictions

------------------------------------------------------------------------

## 📈 Results Summary

Clean Accuracy: - ResNet-18: 73.67% - MobileNetV2: 76.05%

Key Findings: - Severe degradation under FGSM - Catastrophic collapse
under PGD - ResNet more stable under Gaussian noise - Both models become
highly miscalibrated under attack

------------------------------------------------------------------------

## 👨‍💻 Authors

Sahil Kumar\
Nitesh Dhakar\
Manipal University Jaipur
