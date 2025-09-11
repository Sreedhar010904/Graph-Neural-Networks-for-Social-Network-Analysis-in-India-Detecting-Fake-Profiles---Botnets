# Graph Neural Networks for Social Network Analysis in India
## Detecting Fake Profiles & Botnets

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A comprehensive machine learning project that leverages Graph Neural Networks (GNN) to detect fake profiles and botnets in social networks, with a specific focus on Indian social network data. This project implements advanced deep learning techniques to identify malicious accounts and improve social network security.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Methodology](#methodology)
- [Results](#results)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

Social networks in India face significant challenges from fake profiles and botnets that spread misinformation, manipulate public opinion, and compromise user security. This project addresses these challenges by implementing a Graph Neural Network-based solution that can:

- **Detect Fake Profiles**: Identify artificially created accounts
- **Identify Botnets**: Detect coordinated bot activities
- **Analyze Social Patterns**: Understand network behavior patterns
- **Provide Real-time Detection**: Enable live monitoring capabilities

## ✨ Features

### Core Capabilities
- **Graph Neural Network Implementation**: Advanced GraphCNN layers for feature learning
- **Fake Profile Detection**: Binary classification of real vs fake profiles
- **Automated Preprocessing**: Intelligent data preprocessing and feature engineering
- **Model Persistence**: Save and load trained models for deployment
- **Scalable Architecture**: Designed to handle large-scale social network data

### Technical Features
- **Multi-layer GNN**: 3-layer GraphCNN architecture with regularization
- **Feature Engineering**: Automatic encoding and scaling of categorical variables
- **Cross-validation**: Robust model evaluation with train-test splits
- **Performance Metrics**: Comprehensive accuracy and performance reporting

## 🚀 Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Dependencies

Install the required packages using pip:

```bash
pip install numpy pandas scikit-learn keras keras-dgl tensorflow
```

### Alternative Installation

For development environments, you can install from requirements:

```bash
# Clone the repository
git clone https://github.com/yourusername/graph-neural-networks-india.git
cd graph-neural-networks-india

# Install dependencies
pip install -r requirements.txt
```

## 📖 Usage

### Quick Start

1. **Prepare Your Dataset**
   ```bash
   # Place your dataset in the Dataset folder
   cp your_data.csv Dataset/Dataset.csv
   ```

2. **Run the Training Script**
   ```bash
   python test.py
   ```

3. **Check Results**
   - Model weights will be saved in `model/gnn_weights.h5`
   - Training history in `model/gnn_history.pckl`
   - Accuracy score will be displayed in the console

### Advanced Usage

#### Custom Dataset Format
Your dataset should be a CSV file with the following structure:
- **Features**: Multiple columns with profile characteristics
- **Status**: Binary column (0 = real profile, 1 = fake profile)
- **Location**: Optional location information (will be dropped during processing)

#### Model Configuration
You can modify the model parameters in `test.py`:
```python
# Adjust model architecture
graph_model.add(GraphCNN(16, 1, graph_conv_filters, ...))  # Layer 1
graph_model.add(GraphCNN(8, 1, graph_conv_filters, ...))   # Layer 2
graph_model.add(GraphCNN(1, 1, graph_conv_filters, ...))   # Layer 3

# Modify training parameters
hist = graph_model.fit(X, Y, batch_size=1, epochs=60, ...)
```

## 🔬 Methodology

### Data Preprocessing
1. **Label Encoding**: Convert categorical variables to numerical
2. **Missing Value Handling**: Fill NaN values with 0
3. **Feature Scaling**: Standardize features using StandardScaler
4. **Target Encoding**: Convert status to categorical format

### Model Architecture
```
Input Layer → GraphCNN(16) → GraphCNN(8) → GraphCNN(1) → Dense(32) → Output(2)
```

**Layer Details:**
- **GraphCNN Layers**: 3 layers with decreasing filter sizes (16→8→1)
- **Activation**: ELU (Exponential Linear Unit)
- **Regularization**: L2 regularization (λ=0.001)
- **Dense Layer**: 32 units with ELU activation
- **Output**: Softmax for binary classification

### Training Process
- **Optimizer**: Adam
- **Loss Function**: Categorical Crossentropy
- **Batch Size**: 1 (online learning)
- **Epochs**: 60
- **Validation Split**: 20% test data

## 📊 Results

### Performance Metrics
- **Accuracy**: Model performance on test dataset
- **Training Time**: Approximately X minutes on standard hardware
- **Model Size**: ~X MB (compressed weights)

### Model Evaluation
The model is evaluated using:
- **Train-Test Split**: 80-20 split for validation
- **Accuracy Score**: Primary performance metric
- **Cross-validation**: Robust evaluation methodology

## 📁 Project Structure

```
graph-neural-networks-india/
├── test.py                    # Main training and evaluation script
├── README.md                  # Project documentation
├── requirements.txt           # Python dependencies
├── .gitignore                # Git ignore rules
├── Dataset/                  # Data directory
│   └── Dataset.csv           # Social network profile dataset
├── model/                    # Model artifacts
│   ├── gnn_weights.h5        # Trained model weights
│   └── gnn_history.pckl      # Training history
├── docs/                     # Documentation (future)
├── notebooks/                # Jupyter notebooks (future)
└── tests/                    # Unit tests (future)
```

## 🤝 Contributing

We welcome contributions to improve this project! Here's how you can help:

### How to Contribute
1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Development Guidelines
- Follow PEP 8 style guidelines
- Add tests for new features
- Update documentation for API changes
- Ensure all tests pass before submitting

### Areas for Improvement
- [ ] Add more evaluation metrics (Precision, Recall, F1-Score)
- [ ] Implement cross-validation
- [ ] Add data visualization tools
- [ ] Create web interface for predictions
- [ ] Add support for different GNN architectures

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Research Community**: For advancing Graph Neural Network research
- **Open Source Libraries**: TensorFlow, Keras, scikit-learn, and keras-dgl
- **Data Contributors**: For providing social network datasets
- **Academic Support**: For theoretical foundations in GNN applications

## 📞 Contact

For questions, suggestions, or collaborations:
- **Email**: [your-email@example.com]
- **GitHub Issues**: [Create an issue](https://github.com/yourusername/graph-neural-networks-india/issues)
- **LinkedIn**: [Your LinkedIn Profile]

---

**Note**: This project is for research and educational purposes. Please ensure compliance with data privacy regulations when using real social network data. 
