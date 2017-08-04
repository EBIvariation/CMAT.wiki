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

# Submitting xrefs from ClinVar to Zooma
Each ClinVar record is associated with one or more traits. When submitting the data to OpenTargets, the trait needs to be specified as an ontological term present in [the Experimental Factor Ontology (EFO)](http://www.ebi.ac.uk/efo/).

Traits in ClinVar may specify ontological terms for the trait name, but often not to a term present in EFO. Cross-references (xrefs) to ontological terms can help in finding a good EFO term for a trait, whether an xref is in EFO itself or an xref can be used as a starting point for searching for a term in EFO later on.

This submission to [Zooma](http://www.ebi.ac.uk/spot/zooma/) is of the mappings of ClinVar trait names to the ontology xrefs present in the ClinVar records.

The mappings of the ClinVar trait name to the specified ontology xrefs are parsed from the ClinVar JSON file into a tsv suitable for submitting to Zooma, excluding any traits which already have mappings in Zooma from trusted data sources (EVA, Open Targets, GWAS, Uniprot).

```bash
python bin/clinvar_jsons/traits_to_zooma_format.py -i [path_to_clinvar_json_file] -o [path_to_output_file]
```

# Trait mapping pipeline
The trait mapping pipeline aims to find a term in EFO corresponding to each trait name from ClinVar.

## Querying Zooma
Zooma is first queried using the trait name.

* If there are any high confidence mappings from EFO then they are output for use and no further processing is taken for that trait name.
* If there are lower confidence mappings from EFO then these are output in a separate curation file, and the process stops here for that trait name.
* If there are high confidence mappings not from EFO then their ontology IDs are used as input for querying OxO (see below)

## Querying OxO
[OxO](http://www.ebi.ac.uk/spot/oxo/) is a tool which finds ontology cross references for provided identifiers.

* Any EFO mappings found within a distance of 1 step are output for use, no further processing for this trait name.
* Any EFO mappings within a distance greater than 1 step are output for curation.

## Output
The output consists of 2 files.

### Finished mappings
This file contains the following columns:

* Trait name from ClinVar
* Ontology URI
* Ontology term label

### Input for manual curation
This file contains the entries that require manual curation, including any trait name with no mappings. It contains the following columns:

* Trait name from ClinVar
* Frequency of this trait in ClinVar
* Zooma mappings:
  * URI
  * Ontology label
  * Confidence
  * Datasource/annotator
* OxO mappings:
  * URI
  * Ontology label
  * Confidence
  * Distance

Any additional mappings made during manual curation should be added to the file containing finished mappings, for use in the evidence string generation.
