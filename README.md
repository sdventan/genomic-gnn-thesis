# Pharmacogenomic Network Analysis Thesis

Undergraduate thesis project at the Asian Institute of Management (AIM), Manila, completed with a team of classmates. The project turns public pharmacogenomic annotations into drug and gene-variant networks, then uses sentiment analysis and community detection to study how drugs and gene variants cluster.

## Overview

Pharmacogenomic databases describe how gene variants affect a person's response to drugs, but the annotations are free text. This project asks whether language models can read these annotations and label each drug-variant link as beneficial, harmful or neutral, and whether those labels can be used to build networks that reveal meaningful groups of drugs and variants.

The work has three parts:
- Compare three sentiment models (BERT, LLaMA and an OpenAI model) against a hand-labelled ground truth.
- Build drug-gene networks in two ways, a naive majority-vote method and a weighted polarity-score method.
- Detect communities and sub-communities in the networks with the Louvain algorithm, and compare the two methods.

## Data

- Source: ClinPGx (formerly PharmGKB) clinical annotation tables. The starting files are in `Genome GNN Files/Initial Datasets/`. See clinpgx.org for the database's terms of use and citation guidance.
- All data comes from public sources. Intermediate and final datasets are in `Genome GNN Files/PGx_Thesis/`.

## Approach

1. Preprocessing: clean and merge the annotation tables, then update the dataset.
2. Ground-truth labelling: team members hand-labelled annotation sentiment (label files are in `PGx_Thesis/Annotation Ground-Truth Labelling/`). TF-IDF keyword mining was also used to explore the annotation text.
3. Sentiment models: BERT, LLaMA and an OpenAI model were run on the annotations and compared with the ground truth.
4. Graph construction: two versions of the drug-gene graph.
   - Naive: majority sentiment score per edge, with agreement ratio between nodes.
   - Weighted: polarity score per edge, with cosine similarity between nodes.
5. Community detection: Louvain on gene-gene, drug-drug and combined networks, then recursive Louvain to find sub-communities.
6. Analysis: community structure, phenotype enrichment (such as toxicity, efficacy and metabolism), sentiment profile, and drug and gene composition. Visualizations are in a separate notebook.

## Key results

Sentiment models against a ground-truth set of 200 annotations:

| Model | Overall accuracy |
| --- | --- |
| BERT | 48.5% |
| LLaMA | 63.5% |
| OpenAI | 64.0% |

- The models had different strengths. LLaMA was best on beneficial annotations (86.4% correct) and OpenAI was best on harmful ones (87.2%). All three struggled with neutral annotations.
- Both graphs have 651 drugs and 2,955 gene variants, with 6,035 drug-gene edges and 100,338 gene-gene edges. The combined network has 3,606 nodes.
- Louvain found 137 communities (modularity 0.706) in the naive combined network and 94 communities (modularity 0.702) in the weighted one.
- Recursive Louvain produced 260 sub-communities for the naive method and 193 for the weighted method.

## My contribution

I was a research team member on this project. I preprocessed and integrated the ClinPGx annotation datasets, evaluated the BERT, LLaMA and OpenAI sentiment models against the ground-truth labels, and helped with graph construction, visualization and network metrics across the drug-gene and gene-gene layers.

## Repository layout

- `Genome GNN Files/Thesis_Notebook_Final.ipynb`: preprocessing, sentiment evaluation, graph construction and community detection.
- `Genome GNN Files/Visualization_Notebook_Final.ipynb`: exploratory analysis and network visualizations.
- `Genome GNN Files/PGx_Thesis/`: intermediate and final data, graphs and labels.
- `Genome GNN Files/Initial Datasets/`: starting annotation tables.

## How to run

1. Create a Python environment and run `pip install -r requirements.txt`.
2. Open the notebooks in Jupyter. Run the thesis notebook first, then the visualization notebook.
3. The OpenAI step needs your own API key as an environment variable. Never commit keys to the repo.

## Team

Group thesis completed with AIM classmates and an adviser.
