## How good am I doing?
You are given triplets coming from reads (gene,barcode,umi)=(g,u,b), and you need to determine an assignment of triplets to N cells:
cell(g,b,u) = {1..N, NA)
Where NA indicates the triplet is filtered as any source of noise. Alternatively you are marginalizing:
u^g_c - number of distinct umis in cell C, gene g, 
{b_i} - sets of barcodes matching each cell
The performance will be based on similarity of the inferred variables (cell assignments, gene expression) with a gold standard  (in the following, B_i stands for cell assignment  of  triplet i and  U^g_c is the gene expression matrix).  For instance: 
Pr(b_i == b_j | B_i == B_j), and Pr(B_i == B_j | b_i == b_j), and similar statistics when stratifying on expected number of umis for a cell (sum(U^g_c)), using 10 groups covering the distribution of umi counts 
Distribution of (u^g_c - U^g_c) ,  using groups of g_c that are stratified for  U^g_c levels (logarithmic bins probably). This is to be done for the optimal association of cells in the gold standard and evaluated solution
sum(|U^g_c - u^g_c|)/sum(U^g_c) 
Distribution of top 100 gene-gene pearson correlations on delta U^g_c-u^g_c , (to evaluate incorporation of systematic biases by the filtering approach)
Additional criteria that do not require gold standard:
Distribution of edit distances as in the UMI-tools paper
Define a measure for overall impact of read filtering + error correction on the resulting matrix (e.g., increased reproducibility of spike-ins;  improved consistency between clustering and sample annotation?). 
D. Suggested reading
The common way to address the first challenge follows the method of Macosko and colleagues (also implemented in the 10x pipeline) - look for an inflection point (or knee) in the distribution of #UMI per cell barcode. Usually, we see a bimodal distribution, which provides an easy heuristic for determining a hard cutoff. These methods do not take error correction into account, and may be somewhat limited as they take into account a somewhat “blunt” view (total #UMI). Notably, an attempt (not entirely successful) to incorporate error correction was reported in the following blog post, by the author of UMI-tools. Several ways to address the second challenge are implemented in the UMI-tools package. This recent tech feature in Nature methods (Apr ‘17) provides an additional good read for issues with UMI errors. A recent biorxiv paper from Lior Pachter’s group proposes a solution for the cell barcode problem using De Bruijn graphs.