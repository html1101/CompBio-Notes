*Regulatory Genomics as Algorithms*

## Core Question
How much of gene regulation can be inferred from sequence alone?

## Lectures
- MIT OCW 6.047 / 6.878 — Regulatory Motifs  
  https://ocw.mit.edu/courses/6-047-6-878-computational-biology-genomes-networks-evolution-fall-2015/
- Modeling and Discovery of Regulatory Motifs: https://www.youtube.com/watch?v=1EMonM7qAU8

## Why This Matters
- This is **string algorithms + probabilistic modeling**
- Regulatory genomics is *not solved*
- Industry relevance: variant interpretation, disease risk, foundation models

## Hands-On Tasks
- Download promoter sequences (±1kb TSS)
- Scan with PWMs (JASPAR)
- Plot motif score distributions
- Compare against GC-matched random sequences

### What to Look For
- Motifs that appear everywhere → likely false positives
- Motifs with sharp positional bias → real regulatory signals
- High GC promoters inflating motif scores

## Make It Yours
Choose **one**:
1. Replace PWMs with k-mer enrichment
2. Build a null model using shuffled sequences
3. Compare housekeeping vs tissue-specific genes

## Project Link
[[RegulatoryCodeProject]]
