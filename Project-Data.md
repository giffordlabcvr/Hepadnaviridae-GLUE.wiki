## Genome Features

Hepadnaviruses have a **[small, circular DNA genome](https://viralzone.expasy.org/9)** ~3 kilobases (Kb) in length.

The genome is characterized by a highly streamlined organization incorporating extensive gene overlap - the open reading frame (ORF) encoding the viral **polymerase (P)** protein occupies most of the genome and typically overlaps at least one of the ORFs encoding the **core (C)**, and **surface (S)** proteins.

Hepadnavirus-GLUE incorporates a [**standard set of hepadnavirus genome features**](https://github.com/giffordlabcvr/Hepadnaviridae-GLUE/blob/master/glue/build/hepadnaFeatures.glue) and defines **[their locations](https://github.com/giffordlabcvr/Hepadnaviridae-GLUE/blob/master/glue/build/hepadnaExplicitFeatureLocations.glue)** on reference genome sequences for each hepadnavirus species.


* * * * *

## Sequence Data

The sequence data in this project are organized into multiple distinct sources. Each source contains data in either GenBank XML or plain FASTA format. The type of data is indicated by the name of the source (all GenBank XML sources contain 'ncbi' in the name).

GenBank XML files are imported into this project directly from [**NCBI GenBank**](https://www.ncbi.nlm.nih.gov/genbank/) using [an appropriately configured](https://github.com/giffordlabcvr/Hepadnavirus-GLUE/blob/master/modules/hepadnaviridaeGenbankXmlPopulator.xml) version of GLUE's **GenBank importer module**. The core Hepadnavirus-GLUE project contains a single NCBI-derived source - [**ncbi-refseqs**](https://github.com/giffordlabcvr/Hepadnavirus-GLUE/tree/master/sources/ncbi-refseqs) - that contains 'master reference' genome sequences for each hepadnavirus species included in this project.

**Hepadnavirus-GLUE** contains reference sequences for all known hepadnavirus species.

![Hepadnavirus host species](./images/hepadna-hosts-3.jpg)

> **Diverse Hepadnavirus Host Species** Left to right: Recent research has identified divergent hepadnaviruses in: (i) [icefish](https://www.sciencedirect.com/science/article/pii/S1931312817303025) and (ii) [spiny lizards](https://www.sciencedirect.com/science/article/pii/S1931312817303025). Viruses closely related to **hepatitis B virus (HBV)**, which infects humans, have been identified in a wide range of mammals including (iii) [woolly monkeys](https://www.pnas.org/content/95/10/5757) and (iv) [duikers](https://www.mdpi.com/1999-4915/11/3/279).

For each hepadnaviral genus, we have created a 'master' reference sequence, as follows:

- **_Orthohepadnavirus_**: Hepatitis B virus, strain ayw ([**NC_003977**](https://www.ncbi.nlm.nih.gov/nuccore/NC_003977))
- **_Avihepadnavirus_**: Duck hepatitis B virus, isolate DHBVQCA34 ([**NC_001344**](https://www.ncbi.nlm.nih.gov/nuccore/NC_001344))
- **_Herpetohepadnavirus_**: Tibetan frog hepatitis B virus, isolate 243398 ([**NC_030446**](https://www.ncbi.nlm.nih.gov/nuccore/NC_030446))
- **_Metahepadnavirus_**: Bluegill hepatitis B virus ([**NC_030445**](https://www.ncbi.nlm.nih.gov/nuccore/NC_030445))
- **_Parahepadnavirus_**: White sucker hepadnavirus, isolate RR173 ([**NC_027922**](https://www.ncbi.nlm.nih.gov/nuccore/NC_027922))

Reference sequences in the core project are linked to auxiliary data in [**tabular format**](https://github.com/giffordlabcvr/Hepadnaviridae-GLUE/blob/master/tabular/hepadna-ncbi-refseqs-side-data.tsv).

* * * * *

## Multiple Sequence Alignments 

Multiple sequence alignments constructed in this study are linked together using GLUE's [**alignment tree**](./alignmenttree.html) data structure. Alignments in the project include:

1. A [**root**](https://github.com/giffordlabcvr/Hepadnaviridae-GLUE/blob/master/alignments/root/hepadnaviridae.aln.fna) alignment constructed to represent proposed homologies between representative members of major hepadnavirus lineages.
2. [**Genus-level**](https://github.com/giffordlabcvr/Hepadnaviridae-GLUE/tree/master/alignments/internal/) alignments constructed to represent proposed homologies between the genomes of representative members of specific hepadnavirus genera.

* * * * *
