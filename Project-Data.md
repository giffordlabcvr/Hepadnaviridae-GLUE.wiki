## Genome Features

Hepadnaviruses have a **[small, circular DNA genome](https://viralzone.expasy.org/9)** ~3 kilobases (Kb) in length.

The genome is characterized by a highly streamlined organization incorporating extensive gene overlap - the open reading frame (ORF) encoding the viral **polymerase (P)** protein occupies most of the genome and typically overlaps at least one of the ORFs encoding the **core (C)**, and **surface (S)** proteins.

Hepadnavirus-GLUE incorporates a [**standard set of hepadnavirus genome features**](https://github.com/giffordlabcvr/Hepadnaviridae-GLUE/blob/master/glue/build/hepadnaFeatures.glue) and defines **[their locations](https://github.com/giffordlabcvr/Hepadnaviridae-GLUE/blob/master/glue/build/hepadnaExplicitFeatureLocations.glue)** on reference genome sequences for each hepadnavirus species.


* * * * *

## GSequence Data

The sequence data in this project are organized into multiple distinct sources. Each source contains data in either GenBank XML or plain FASTA format. The type of data is indicated by the name of the source (all GenBank XML sources contain 'ncbi' in the name).

GenBank XML files are imported into this project directly from [**NCBI GenBank**](https://www.ncbi.nlm.nih.gov/genbank/) using [an appropriately configured](https://github.com/giffordlabcvr/Hepadnavirus-GLUE/blob/master/modules/hepadnaviridaeGenbankXmlPopulator.xml) version of GLUE's **GenBank importer module**. The core Hepadnavirus-GLUE project contains a single NCBI-derived source - [**ncbi-refseqs**](https://github.com/giffordlabcvr/Hepadnavirus-GLUE/tree/master/sources/ncbi-refseqs) - that contains 'master reference' genome sequences for each hepadnavirus species included in this project.

* * * * *