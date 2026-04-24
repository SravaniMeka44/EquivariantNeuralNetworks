# Equivariant Neural Networks under Geometric Symmetry Groups

This project implements neural networks that are explicitly equivariant to geometric symmetry groups, going beyond standard CNN translation equivariance.

## 🚀 Key Idea
Instead of enforcing symmetry via data augmentation, we design neural networks that are *equivariant by construction* using:
- Fourier domain representations
- Group actions as permutations of frequencies
- Schur’s Lemma for structured linear operators

## 🧩 Implementations

### 1️⃣ 1D Reflection Equivariant Model
- Dataset: MNIST-1D
- Frequency-wise linear transformations
- Reflection handled via frequency pairing

### 2️⃣ 2D Diagonal Reflection Model
- Dataset: MNIST (28×28)
- Explicit Schur decomposition:
  - Symmetric (+) and antisymmetric (−) components
- Exact equivariance to diagonal reflection

### 3️⃣ 2D D4 Equivariant Model
- Full dihedral group (rotations + reflections)
- Automatic:
  - Orbit computation
  - Permutation representations
  - Commutant basis via SVD
- Exact equivariance (verified numerically)

## 🧠 Core Concepts
- Group Theory (D4 symmetry group)
- Fourier Transform on discrete grids
- Orbit decomposition
- Schur’s Lemma
- Representation theory

## 📊 Results
- Equivariance error: ~1e-9 (numerical precision)
- Accuracy:
  - Diagonal model: ~91%
  - D4 model: ~84%

## ⚙️ Pipeline
Input → FFT → Equivariant Layer → Bias → Activation → Filtering → Downsampling → IFFT → Classifier

## 🔬 Key Contribution
A **Fourier-domain equivariant architecture** where:
- Equivariance is enforced via **orbit-wise commutant operators**
- No filter rotations or interpolation required
- Exact symmetry preservation

## 🔮 Future Work
- Extend to wallpaper groups
- Improve computational efficiency
- Extend to 3D symmetry groups

---

## ✨ Author
Sravani Meka  
MSc Research Project – Technische Hochschule OWL
