# Comparing Brain and AI Representations with RSA

## Project Overview

This project compares how the human brain and two AI models represent seven object categories:

- face
- house
- cat
- bottle
- scissors
- shoe
- chair

The main question is:

**Do the relationships between object categories in the human brain look similar to the relationships learned by AI models?**

The project uses three sources of representations:

1. **Human brain:** fMRI data from the Haxby dataset.
2. **ResNet50:** visual features extracted from images.
3. **MiniLM:** semantic embeddings generated from category names.

The comparison is based on Representational Similarity Analysis (RSA).

## Methods

### 1. Human Brain Representations

The project uses the Haxby fMRI dataset from six participants.

The main brain region of interest is the **ventral temporal (VT) cortex**. Two additional regions, the face area and house area, are also examined.

For each participant:

1. The fMRI data are loaded.
2. A brain mask selects the voxels inside the region of interest.
3. The data are transformed into a matrix where rows represent time points and columns represent voxels.
4. The average activity pattern is calculated for each category.
5. The shared average pattern across categories is removed.
6. Pairwise distances between category patterns are calculated.

The result is a **Representational Dissimilarity Matrix (RDM)** for each participant and region. The VT RDM is then averaged across the six participants.

The brain analysis includes eight categories because the original Haxby data also contain `scrambledpix`. This category is excluded from the final comparison with the AI models, leaving the seven object categories listed above.

### 2. ResNet50 Visual Representations

ResNet50 is a convolutional neural network that was already trained on ImageNet.

In this project, ResNet50 is used as a **feature extractor**, not as a classifier.

The final classification layer is removed. Each image is passed through the remaining network, and the resulting visual feature vector is collected.

The feature vectors are averaged within each category. A pairwise cosine-distance matrix is then calculated to create the ResNet50 RDM.

### 3. MiniLM Semantic Representations

MiniLM is a language model that converts text into numerical vectors called **embeddings**.

The seven category names are passed to `all-MiniLM-L6-v2`. The resulting embeddings represent the words in a semantic space.

Cosine distance is used to calculate the MiniLM RDM.

### 4. Representational Similarity Analysis (RSA)

RSA compares the structure of two RDMs.

In simple terms, it asks whether pairs of categories that are more different in one system are also more different in another system.

The project uses **Spearman correlation** to compare the upper triangles of the RDMs. Spearman correlation measures how similar the rank order of the distances is.

- A value close to `+1` means the distance patterns are similar.
- A value close to `0` means there is little rank-order relationship.
- A value close to `-1` means the rank orders are opposite.

Brain distances are calculated using correlation distance. ResNet50 and MiniLM distances are calculated using cosine distance. RSA compares the rank order of distances, rather than requiring the distance values to have the same scale.

### 5. Permutation Test

A permutation test is used to evaluate whether the observed similarity could occur by chance.

The category labels are randomly shuffled, and the correlation is recalculated. This process is repeated 5,000 times to create a null distribution.

The observed correlation is compared with this null distribution to calculate a permutation p-value.

The current notebook uses a one-sided test: it counts how often a shuffled correlation is greater than or equal to the observed correlation.

## Results

The reported comparison results are:

| Comparison | Spearman correlation | Permutation p-value |
|---|---:|---:|
| Human Brain vs ResNet50 | 0.6403 | 0.0036 |
| Human Brain vs MiniLM | 0.0623 | 0.7860 |
| ResNet50 vs MiniLM | 0.1260 | 0.6006 |

The strongest relationship was found between the human brain and ResNet50.

This suggests that, for these seven categories, the visual representations learned by ResNet50 had a similar relational structure to the representations measured in the ventral temporal cortex.

MiniLM did not show a meaningful relationship with the brain RDM in this analysis.

**Important:** This result does not mean that ResNet50 and the human brain work in the same way. It only indicates a similarity between their category-level representational structures in this analysis.

## Main Concepts

| Term | Simple explanation |
|---|---|
| fMRI | A method for measuring brain activity indirectly through changes related to blood oxygenation. |
| Voxel | A small 3D unit in an MRI image, similar to a pixel in a 2D image. |
| ROI | Region of Interest; a selected brain region used for analysis. |
| Feature extraction | Turning an image into a numerical representation that a model can use. |
| Embedding | A numerical vector representing information such as the meaning of a word. |
| RDM | A matrix showing how different or similar the category representations are. |
| RSA | A method for comparing the structure of representations across different systems. |
| MDS | A method that places categories in a low-dimensional space while approximately preserving their distances. |

## Project Structure

```text
.
├── Fmri.ipynb
├── README.md
└── requirements.txt
```

## Installation

It is recommended to use a virtual environment.

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Then start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Fmri.ipynb` and run the cells in order.

The notebook downloads the Haxby dataset and the pretrained MiniLM and ResNet50 model weights when they are needed. Internet access may be required for the first run.

### PyTorch note

PyTorch installation can depend on your operating system and whether you want CPU or GPU support. If the standard installation from `requirements.txt` does not work for your system, follow the official PyTorch installation instructions:
https://pytorch.org/get-started/locally/

## Notes and Limitations

- The brain analysis uses data from six participants.
- The main brain RDM used in the AI comparison is the average VT RDM across participants. Individual participant-level RSA results are not reported here.
- The final comparison uses seven categories. The `scrambledpix` category is only included in the initial brain analysis.
- The number of categories is small, so the results should be interpreted as an exploratory analysis.
- The category order must be identical across the brain, ResNet50, and MiniLM RDMs before comparing them. ResNet stimulus keys may use plural names, so category names should be mapped explicitly.
- The permutation test shuffles category labels. It does not create new participants or new brain measurements.

## References

- Haxby et al. (2001). *Distributed and overlapping representations of faces and objects in ventral temporal cortex*. Science.
- He et al. (2016). *Deep Residual Learning for Image Recognition*. CVPR.
- Reimers and Gurevych (2019). *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*. EMNLP.

## Author

Sarah Alipour
