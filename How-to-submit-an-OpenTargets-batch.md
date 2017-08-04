Please follow the instructions below in order to create and submit an OpenTargets batch using ClinVar data.

# Preparing ClinVar data
ClinVar XML file is converted into a JSON file. JSON strings are in Cellbase's format.
This JSON file is then filtered, excluding records without an allowed clinical significance.

```bash
python bin/clinvar_jsons/extract_pathogenic_and_likely_pathogenic_variants.py -i [path_to_input_json_file] -o [path_to_output_file]
```

# Gene and consequence type mappings
A file containing coordinate, allele, variant type and ID information needs to be given to OpenTargets so they can map the ClinVar records to an affected gene and consequence type.

```bash
python bin/gene_mapping/gene_map_coords.py -i [path_to_clinvar_variant_summary_file] -o [path_to_output_file]
```

The columns in the tsv output file are:
* Chromosome
* Start position
* Stop position
* Reference allele
* Alternate allele
* Strand
* Structural variant type (calculated in script)
* RCV ID (ID for a ClinVar record)
* rs ID
* sv ID
* NCBI gene ID
* Variant type (as specified by ClinVar)

This output file should be sent to Chuang-Kee from OpenTargets. They will fed it into their mapping pipeline, which consists of VEP and some internal custom software. The tsv file returned by Open Targets has the columns:

* Variant (rs ID, sv ID, coordinate and alleles, or RCV)
* na (unused)
* Ensembl gene ID
* HGNC gene symbol
* Functional consequence
* na (unused)

