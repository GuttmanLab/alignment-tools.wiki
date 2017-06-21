IntronExonSplitter accepts a BAM file of alignments and a BED file of gene annotations; categorizes the alignments as exonic, intronic or unclassifiable relative to the annotations; and outputs each alignment into one of three BAM files corresponding to its category.

IntronExonSplitter is not as flexible as the bedtools suite of programs, but it has a few advantages:

1. IntronExonSplitter considers both reads in a paired-end fragment together. Each fragment is represented as a genomic interval with internal gaps corresponding to spliced-out regions and/or the fragment insert.

2. IntronExonSplitter will call a fragment as unclassifiable if two annotations provide conflicted information (typically when dealing with different gene isoforms).

### Flags

| flag                  | default value    | description                                          |
| --------------------- | ---------------- | ---------------------------------------------------- |
| --bam [FILE]          | N/A (required)   | input BAM file of alignments                         |
| --genes [FILE]        | N/A (required)   | input BED file of gene annotations                   |
| --exons [FILE]        | exons.bam        | output BAM file of alignments classified as exonic   |
| --introns [FILE]      | introns.bam      | output BAM file of alignments classified as intronic |
| --unclassified [FILE] | unclassified.bam | output BAM file of unclassified alignments           |
| --exonpadding [INT]   | 0                | extends exon boundaries by this many bases           |
| --stranded            | N/A              | consider strandedness when calculating overlap       |
| --debug               | N/A              | print internal tree structures as BED files for IGV  |
| --help                | N/A              | print help menu and exit                             |
| --version             | N/A              | print version number and exit                        |