The EVE-focussed project layer extends Hepadnavirus-GLUE's schema with tables capturing EVE-specific data.

These extensions are defined in [this file](https://github.com/giffordlabcvr/Hepadnaviridae-GLUE-EVE/blob/main/glue/build/eve/ehbvSchemaExtensions.glue) and comprise two custom tables: 'locus_data' and 'refcon_data'.

Both these custom tables are linked to the main 'sequence' table via the 'sequenceID' field.

The 'locus_data' table contains EVE locus information: e.g. species, assembly, scaffold, location coordinates.

The 'refcon_data' table contains summary information for individual EVE insertions. It refers to the reference sequences constructed to represent each insertion, which reflect our best efforts to reconstruct progenitor virus sequences as they might have looked when they initially integrated into the germline of ancestral species.