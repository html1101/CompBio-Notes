*Single-Cell Data and Emergent Structure*

## Core Question
Are cell types discrete or continuous?

## Lectures
- MIT 7.91J Foundations of Computational Biology  
  https://ocw.mit.edu/courses/7-91j-foundations-of-computational-biology-fall-2014/
- Scanpy tutorials  
  https://scanpy.readthedocs.io/en/stable/tutorials.html

## Why This Matters
- Single-cell dominates modern bioinformatics
- Clustering is **not well-defined**
- Many papers over-interpret clusters

## Hands-On Tasks
- Load PBMC scRNA-seq data
- Normalize + filter
- PCA → UMAP
- Leiden clustering

## What to Look For
- Cluster stability under parameter changes
- Continuous gradients vs sharp boundaries
- Marker genes with overlapping expression

## Make It Yours
- Vary clustering resolution → track instability
- Compare Leiden vs hierarchical clustering
- Add pseudotime (diffusion maps)

## Project Link
[[CellStateLandscapes]]
