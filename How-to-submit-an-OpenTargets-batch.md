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

# Submitting ClinVar xrefs to Zooma
Each ClinVar record is associated with one or more traits. When submitting the data to OpenTargets, the trait needs to be specified as an ontological term present in [the Experimental Factor Ontology (EFO)](http://www.ebi.ac.uk/efo/).

Traits in ClinVar may specify ontological terms for the trait name, but often not to a term present in EFO. Cross-references (xrefs) to ontological terms can help in finding a good EFO term for a trait, whether an xref is in EFO itself or an xref can be used as a starting point for searching for a term in EFO later on.

This submission to [Zooma](http://www.ebi.ac.uk/spot/zooma/) is of the mappings of ClinVar trait names to the ontology xrefs present in the ClinVar records.

The mappings of the ClinVar trait name to the specified ontology xrefs are parsed from the ClinVar JSON file into a tsv suitable for submitting to Zooma, excluding any traits which already have mappings in Zooma from trusted data sources (EVA, Open Targets, GWAS, Uniprot).

```bash
python bin/clinvar_jsons/traits_to_zooma_format.py -i [path_to_clinvar_json_file] -o [path_to_output_file]
```
