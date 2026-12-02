# DuoBind

DuoBind is a sequence-based framework for protein–peptide
interaction classification and peptide-conditioned binding-site
prediction.

## 1 Installation

### 1.1 Clone the repository

```bash
git clone https://github.com/200011021/DuoBind.git
cd DuoBind/DuoBind
```

### 1.2 Create conda environment

```bash
conda create -n duobind -c conda-forge python=3.12.13
conda activate duobind
```

### 1.3 Requirements

Install PyTorch with CUDA 12.8 support:

```bash
pip install torch==2.7.1 --index-url https://download.pytorch.org/whl/cu128
```

Install the remaining dependencies using the requirements.txt file:

```bash
pip install -r requirements.txt
```

### 1.4 Pretrained model

Our model utilizes ESM-C for sequence representation.
The original pretrained model can be downloaded from
[ESM-C 600M](https://huggingface.co/EvolutionaryScale/esmc-600m-2024-12).

ESMCpep is obtained by further training ESM-C on short
peptide sequences.

## 2 Usage

DuoBind supports protein–peptide interaction classification
and peptide-conditioned binding-site prediction through
`train_frag.py` and `train_binding_site.py`, respectively.

For data preparation and experimental settings, please
refer to the paper and Supplementary Methods.

## 3 Acknowledgements

Our implementation builds on
[High-PepBinder](https://github.com/mqyii/High-PepBinder)
and [ESM-C](https://github.com/evolutionaryscale/esm).
We thank the authors for making their code and pretrained
models publicly available.
