
## Requirements

#### GCN
```
python==3.11.3
torch==2.0.1
torch-geometric==2.3.1
sentence-transformers==2.2.2
```
### Parser Tool
```
Python 2.7
Tensorflow 1.3
```

### Installation
- [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/en/latest/notes/installation.html)
- [Sentence Transformer](https://www.sbert.net/)
- [Tensorflow](https://www.tensorflow.org/install/pip)
### Preparing datasets
```
bash run_preprocess.sh
```
### Training
```
bash run_train.sh
```
### Evaluate
```
bash run_eval.sh
```

### Acknowledgements
This project is built upon MMGCN (Jingwen Hu et al.), DialogueRNN (Navonil Majumder et al.).
