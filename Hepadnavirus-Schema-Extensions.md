**Hepadnaviridae-GLUE-EVE** extends Hepadnavirus-GLUE's schema with custom tables for capturing EVE-specific data.

Schema extensions are defined in [this project build file](https://github.com/giffordlabcvr/Hepadnaviridae-GLUE-EVE/blob/main/glue/build/eve/ehbvSchemaExtensions.glue).

The extsensions comprise two custom tables:

1. 'locus_data'
2. 'refcon_data'

Both these custom tables are linked to the main 'sequence' table via the 'sequenceID' field.

The 'locus_data' table contains EVE locus information: e.g. species, assembly, scaffold, location coordinates.

The 'refcon_data' table contains summary information for individual EVE insertions. It refers to the reference sequences constructed to represent each insertion, which reflect our best efforts to reconstruct progenitor virus sequences as they might have looked when they initially integrated into the germline of ancestral species.