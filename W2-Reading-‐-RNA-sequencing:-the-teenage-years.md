# Overview

Notes for the week 2 reading "RNA sequencing: the teenage years" (Stark et al., 2019)

# Entry

## Advances in RNA-seq technologies

* Short-read cDNA sequencing for DGE -- the de facto method for quantifying transcriptome-wide gene expression. Cheap, easy to implement, generates comprehensive, high-quality data. Imperfections and biases may be introduced at multiple steps, particularly for long or highly variable transcript isoforms. Also from computational steps.
* Long-read cDNA seq. -- Reduced ambiguity in mapping and false positive splice junctions. Transcriptase generates cDNA from full and truncated RNA (e.g. degradation). Could use transcriptases that selectively convert 5' capped mRNAs, but these have been shown to negatively affect read length.
* Long-read direct RNAseq. -- sequencing without converting to cDNA. Can improve isoform detection, can estimate polyA tail length, could detect RNA base modifications.

## Improvements in RNA-seq library prep

Improvements include:

* Enriching RNA 3' ends for Tag RNA-seq and alt. polyadenlyation analysis.
* Enriching 5' ends for transcription start site mapping
* Use of unique molecular identifiers (UMI) for detecting PCR duplicates
* Improving analysis of degraded RNA.

## Designing better RNA-seq experiments

* Replication and experimental power -- better to have more biological replicates. Suggested a minimum of 6.
* Optimal read depth-- If only relative changes are required, and adequate replicates, can make do with a lower seq. depth.
* Parameters: read length, single or paired end -- Most important to be able to map reads, regardless of length. Unless for qualitative analysis, shorter and single end is also sufficient

## RNA-seq data analysis 

* Phase 1 - alignment and assembly of sequencing reads -- HISAT, TopHast, STAR (rely on ref. genome). Could also do transcriptome assembly step, e.g. StringTie and SOAPdenovo-Trans -- use gaps identified in assembly to derive exon boundaries and possible splice sites. This may benefit from longer or paired end seq. Alignment free: Salmon, Sailfish, Kallisto -- associate seq. reads directly with transcripts without a separate quantification step. Less accurate with low-abundance or short scripts.
* Phase 2 - quantification of transcript abundance -- Assign to genes or transcripts. Common tools include RSEM, CuffLinks, MMSeq, HTSeq, and alignment free quantification in Phase 1.
* Phase 3 - filtering and normalisation -- Could attempt to use multiple methods to compare, as methods can have significant effect on results. Also, "spike-in control" RNAs? 
* Phase 4 - differential expression modelling -- include tools like edgeR, DESeq, limma+voom. Differential isoform expression: CuffDiff, MMSEQ, Ballgown, tend to require mroe computational power and varying results. Previous steps have strong effect on the results here.

## Beyond bulk RNA-seq analysis

* Single-cell analysis woth scRNAseq
* Spatially resolved RNA-seq methods, e.g. spatial encoding, in situ transcriptomics
* Beyond steady-state RNA analysis: measuring active transcription (nascent RNA approaches, challenging due to short half-life and low abundance).
* Beyond gene expression analysis: RNA-RNA interactions can reveal insights into the structurome. e.g. Probing RNA structure via intramolecular RNA interactions, intermolecular RNA-RNA interactions, RNA-protein interactions e.g. ChIP-seq.
 
# References

Stark, R., Grzelak, M., & Hadfield, J. (2019). RNA sequencing: the teenage years. Nature Reviews Genetics, 20(11), 631–656. https://doi.org/10.1038/s41576-019-0150-2