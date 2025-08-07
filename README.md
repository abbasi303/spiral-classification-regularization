# Deep Learning Spiral Classification

A comprehensive implementation of neural network classification on a 3-class spiral dataset, demonstrating regularization techniques and their impact on model performance.

## 📋 Overview

This project implements and compares neural network models for classifying a noisy 3-class spiral dataset. The main focus is on demonstrating the effectiveness of regularization techniques in preventing overfitting and improving generalization.

## 🎯 Key Features

- **Custom spiral data generation** with configurable noise levels
- **Baseline MLP implementation** for performance comparison
- **Regularized neural network** with multiple regularization techniques
- **Comprehensive visualization** of data, learning curves, and decision boundaries
- **Detailed performance analysis** and model comparison

## 🛠️ Dependencies

```bash
numpy
matplotlib
scikit-learn
tensorflow
```

## 📊 Dataset

The project uses a synthetically generated 3-class spiral dataset with:
- **600 total points** (200 per class)
- **2D feature space** (x, y coordinates)
- **Configurable noise level** (default: 0.4)
- **Balanced classes** with stratified train/test split (80/20)

## 🏗️ Model Architecture

### Baseline Model
- **Input layer**: 2 features
- **Hidden layers**: 2 × 100 neurons with ReLU activation
- **Output layer**: 3 neurons with softmax activation
- **Total parameters**: ~10.7K

### Regularized Model
Same architecture with added regularization:
- **L2 weight decay**: 1e-4 on hidden layers
- **Dropout**: 0.3 between layers
- **Early stopping**: patience=20, restores best weights

## 📈 Results

| Model | Test Accuracy | Key Characteristics |
|-------|---------------|-------------------|
| Baseline | 91.7% | Shows overfitting after ~300 epochs |
| Regularized | 96.67% | Smoother decision boundary, better generalization |

## 🔧 Hyperparameter Tuning

### Learning Rate Analysis
- **0.1**: Fast but unstable (loss spikes, diverging gradients)
- **0.001**: Too slow (>1000 epochs needed)
- **0.01**: Optimal balance (stable, converges in ~200 epochs)

### Architecture Selection
- Started with smaller networks (1×50 neurons)
- Incrementally increased to 2×100 neurons
- Balanced model capacity with parameter efficiency

## 📁 Project Structure

```
Deep Learning 01/
├── py.ipynb           # Main Jupyter notebook
└── README.md          # This file
```

## 🚀 Usage

1. **Open the notebook**: Launch `py.ipynb` in Jupyter or VS Code
2. **Run all cells sequentially**: Each section builds on the previous one
3. **Experiment with parameters**: Modify noise levels, architecture, or regularization strength

### Key Sections

1. **Imports & Utilities**: Required libraries and dependencies
2. **Data Generation & Visualization**: Create and visualize the spiral dataset
3. **Train/Test Split & Encoding**: Prepare data for training
4. **Baseline MLP**: Reference model without regularization
5. **Regularized MLP**: Enhanced model with regularization techniques
6. **Training**: Model training with early stopping
7. **Evaluation**: Performance analysis and visualization
8. **Reflection**: Detailed analysis of design decisions

## 🎨 Visualizations

The project includes several informative visualizations:
- **Dataset scatter plot**: Shows the 3-class spiral structure
- **Learning curves**: Training and validation loss/accuracy over epochs
- **Decision boundaries**: Model predictions across the feature space
- **Performance comparison**: Side-by-side baseline vs. regularized results

## 🔍 Key Insights

### Regularization Impact
- **L2 regularization** prevents weight explosion
- **Dropout** reduces neuron co-adaptation
- **Early stopping** prevents overfitting to training data
- **Combined effect**: 5% accuracy improvement and smoother decision boundaries

### Design Decisions
- **Architecture choice**: 2×100 neurons provide sufficient capacity without excessive complexity
- **Learning rate**: 0.01 offers optimal convergence speed and stability
- **Regularization strength**: Carefully tuned to balance bias-variance tradeoff

## 🚀 Future Improvements

- **Hyperparameter optimization** using Keras-Tuner or similar tools
- **Alternative optimizers** (SGD+momentum, RMSProp)
- **Learning rate scheduling** (ReduceLROnPlateau, cyclical LR)
- **Architectural enhancements** (residual connections, attention mechanisms)
- **Data augmentation** (rotations, noise injection)

## 📚 Learning Objectives

This project demonstrates:
- Neural network implementation with TensorFlow/Keras
- Regularization techniques for preventing overfitting
- Hyperparameter tuning strategies
- Model evaluation and visualization
- Scientific approach to model development

## 🤝 Contributing

Feel free to experiment with:
- Different regularization techniques
- Alternative architectures
- Various optimization strategies
- Enhanced visualization methods

## 📄 License

This project is for educational purposes and is part of the Atomcamp Deep Learning curriculum.
