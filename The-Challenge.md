# The Challenge

## The problem. Two sources of inaccuracy in single-cell RNA-seq data are: 
Ambient mRNA that is present in the cell suspension and presumably results from cells that are damaged during preparation
Barcode or UMI errors introduced during synthesis, reverse transcription, amplification, library prep or sequencing.
 
## The challenge. There are three ensuing challenges
Label barcodes or barcodes-sets with a cell/not-cell tag. This may involve grouping or clustering of barcodes to represent single cells, to account for noisy sequencing/synthesis of barcodes
Within barcode-sets that are labeled as “cell”, label raw UMIs as “molecules” or “noise”. This should aim to correct synthesis/amplification and sequencing errors of UMIs (in other words: avoid over-counting of PCR duplicates due to UMI sequencing errors).

C. Tasks 
*For challenge 1, evaluation can be aided by the specific datasets (below) where some notion of ground truth will be available. See next section for performance criteria. 
Estimate the extent of cell barcode and UMI errors  (incl truncation) in the different datasets 
Benchmark with:
challenge 1: knee method and a naive error correction 
challenge 2:  UMI tools, cutoff on #reads
For challenge 1: think about specs for an algorithm that combines error correction with cell identification. Considerations include:
 Examine additional cell-barcode level covariates (in addition to #UMI), which might be predictive of real cells (e.g., complexity, #genes, %genome not gene etc.)
Characterize barcode errors in different protocols (e.g., position, substitutions)
Discuss alternative strategies for error correction (e.g., generalized suffix trees; max likelihood)