# oamd-bio-test-data

This repository contains test data to be used for automated testing of Advance Molecular Detection Platform pipelines. 

> ⚠️ **Do not merge your test data to `master`! Each pipeline has a dedicated branch (and a special one for modules)**

## Introduction

ph-core's set up mirrors that of nf-core. ph-core is a collection of high quality Nextflow workflows, subworkflows, and modules related to genomic surveillance. This repository contains various files for CI and unit testing of ph-core pipelines and infrastructure.

The principle for ph-core test data is the same as nf-core test data in that the data should be as small as possible, as large as necessary. Please see the [guidelines](https://nf-co.re/docs/contributing/test_data_guidelines) for nf-core test datasets for more detailed information.

## Downloading test data

Due the large number of large files in this repository for each pipeline, we highly recommend cloning only the branches you would use.

```bash
git clone <url> --single-branch --branch <pipeline/modules/branch_name>
```

To subsequently clone other branches[^1]

```bash
git remote set-branches --add origin [remote-branch]
git fetch
```

## viralrecon test data provenance

Read data and reference sequences listed here come from public INSDC records (NCBI SRA, GenBank, ENA). NCBI places no restrictions on the use or distribution of these data, but submitters may claim rights in what they submitted (see the [NCBI policies](https://www.ncbi.nlm.nih.gov/home/about/policies/)); cite the BioProject or accession when you reuse them. The CC0 dedication below does not change the terms of the source data. The simulated reads were made for these tests.

### `genomes/freyja/`

Pinned Freyja files for the viralrecon `test_nanopore` pipeline test (`--freyja_barcodes`, `--freyja_lineages`), so the test does not download a new database on every run.

- `usher_barcodes.feather` and `curated_lineages.json`, written by `freyja update` (Freyja 2.0.3, container `quay.io/biocontainers/freyja:2.0.3--pyhdfd78af_0`, the version in the pipeline's Freyja modules).
- Barcode update stamp from `freyja update`: `12_17_2026-05-07`.
- Regenerate with: `docker run --rm -v $PWD:/w -w /w quay.io/biocontainers/freyja:2.0.3--pyhdfd78af_0 freyja update --outdir freyja_db`.

### `genomes/measles/vadr/mev_test.tar.gz`

A small single-reference VADR model library (model key `mev_test`) for the viralrecon `test_measles` pipeline test (`--vadr_model_dir <this file> --vadr_model_name mev_test`). It checks that VADR runs and produces stable tables; it does not replace the production measles (`mev`) models.

- Source: `genomes/measles/D8_9171_REF/D8_9171_REF.fasta` and `D8_9171_REF.gff` on this branch (gene and CDS features N, P/V/C, M, F, H, L), converted to a 5-column feature table.
- Built with VADR 1.7 in `staphb/vadr:1.7`, the `VADR_RUN` container: `v-build.pl -f --infa build.fasta --inft D8_9171_REF.tbl --group Measles --subgroup D8 D8_9171_REF D8_9171_REF`. v-build needs an accession.version sequence name, so `build.fasta` names the sequence `D8_9171_REF.1`; the feature table header is `>Feature D8_9171_REF` (the model name).
- Library: the v-build `.minfo`, `.cm` and `.fa` files copied to `mev_test.*` (with the `D8_9171_REF.vadr.protein.*` BLAST files and the protein HMMs as `mev_test.hmm`), then `cmpress`, `hmmpress`, `makeblastdb -dbtype nucl` and `esl-sfetch --index`. The archive holds one `mev_test/` folder, which the pipeline's `UNTAR` extracts.
- Check, in a container limited to 2 CPUs and 6 GB: with the test's arguments (`--noseqnamemax --glsearch -s -r --split --cpu 2 --mdir mev_test --mkey mev_test`), D8_9171_REF, B3_MK513622_REF and an N-masked B3 sequence all PASS (all 12 gene and CDS features annotated in the N-masked sequence), in 1 to 2 s and under 100 MB. Full `cmalign` (VADR's default) needs more than 15 GB for a 16 kb genome, so the test uses glsearch.

### `genomes/measles/D8_9171_REF/`, `genomes/measles/B3_MK513622_REF/` and their `.tar.gz` copies

Measles reference bundles: FASTA, FASTA index, GFF, chromosome sizes, Bowtie2 index and snpEff database; `D8_9171_REF` also has CDS and protein FASTA files and the pre-computed QUAST report `quast_reference/report.tsv`. The `.tar.gz` files hold these bundles for `test_measles_coinfection`, which extracts them as `--reference_base`; their FASTA sequences match the folders.

- `B3_MK513622_REF`: GenBank [MK513622.1](https://www.ncbi.nlm.nih.gov/nuccore/MK513622.1), "Measles virus genotype B3 strain MVs/Padova.ITA/24.17/1[B3], complete genome" (15,678 nt; the sequence is identical).
- `D8_9171_REF`: the measles genotype D8 reference "9171" (15,894 nt) of the oamd-bio-nf-configs measles configuration. TODO: record its source (accession or CDC specimen).
- `genomes/serotype_refs/measles.fasta`: the two sequences above, the discrimination FASTA (`--serotype_refs`) of `test_measles_coinfection`.
- TODO: record how the GFFs, snpEff databases and Bowtie2 indexes were built.

### `samples/measles_*` and `samplesheet/samplesheet_measles_testdata.csv`

5,000 read pairs each from SRA runs [SRR26064243](https://www.ncbi.nlm.nih.gov/sra/SRR26064243) and [SRR26544960](https://www.ncbi.nlm.nih.gov/sra/SRR26544960) (BioProject [PRJNA1017431](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1017431), "Canadian Measles virus surveillance data from 2018 to 2020", Public Health Agency of Canada, Illumina MiSeq). Used by `test_measles`. TODO: record the downsampling command.

### `samples/test_sample_*`, `samples/negative_control_28_*` and `samplesheet/samplesheet_highdepth_coinfection_testdata.csv`

Synthetic metagenomes for `test_measles_coinfection` and the `REFERENCE_SELECTION` subworkflow test. The background reads are from SRA runs of a human sputum metatranscriptome (BioProject [PRJNA1176127](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1176127), Sun Yat-sen University, Illumina NovaSeq X). Simulated measles read pairs (named `pairN/1` and `pairN/2`, 150 bp, `mode=illumina-pe`) were added to three samples. The expected references are those the viralrecon tests assert.

| Sample                | Background read pairs                                                    | Simulated measles read pairs | Expected references                            |
| --------------------- | ------------------------------------------------------------------------ | ---------------------------- | ---------------------------------------------- |
| `test_sample_2`       | 156,850 from [SRR31126969](https://www.ncbi.nlm.nih.gov/sra/SRR31126969) | 25,000                       | `D8_9171_REF` (dominant) and `B3_MK513622_REF` |
| `test_sample_3`       | 475,000 from [SRR31126972](https://www.ncbi.nlm.nih.gov/sra/SRR31126972) | 25,000                       | `D8_9171_REF`                                  |
| `test_sample_5`       | 475,000 from [SRR31126972](https://www.ncbi.nlm.nih.gov/sra/SRR31126972) | 25,000                       | `D8_9171_REF` (dominant) and `B3_MK513622_REF` |
| `negative_control_28` | 500,000 from [SRR31126977](https://www.ncbi.nlm.nih.gov/sra/SRR31126977) | none                         | none; the default reference is used            |

TODO: record the read simulator, its settings and the D8/B3 proportions.

### `samples/dengue_*` and `samplesheet/samplesheet_dengue_testdata.csv`

About 25,000 read pairs each from SRA runs [SRR27846053](https://www.ncbi.nlm.nih.gov/sra/SRR27846053) and [SRR27846257](https://www.ncbi.nlm.nih.gov/sra/SRR27846257) (BioProject [PRJNA1072696](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1072696), "OUCRU Yale dengue virus genomic epidemiology", Yale University, Illumina NovaSeq 6000 amplicon reads), one DENV1 and one DENV2 sample. Used by `test_dengue`. TODO: record the downsampling command.

### `samplesheet/samplesheet_dengue_duplicate_fastq.csv`

The two dengue samples above, with `dengue_SRR27846053` listed twice with the same FastQ files. Used by `test_duplicate_fastq`, which checks that the pipeline stops when a samplesheet lists the same FastQ file more than once. It adds no data.

### `genomes/dengue/v1.0.2.tar.gz`

Dengue reference bundle v1.0.2 for `test_dengue`: for `DENV1` to `DENV4` the FASTA, FASTA index, GFF, CDS and protein FASTA, Bowtie2 index, snpEff database, primer BED and coverage-regions BED, plus `serotype_discrimination_refs_full_genomes.fasta`.

- Primers: `DENVn/DENVn.primer.bed` (70 to 75 primers per serotype). The oamd-bio-nf-configs dengue configuration names the production primers "Dengue Program per-serotype primers (DENV_Refs_updated, v1.0.2)". These files have the same sizes as the production static assets; the static-asset manifest records S3 ETags, which do not confirm the content. TODO: confirm the primer source with the Dengue Program and compare with the production files (md5 here: `DENV1` `4e0d31036d69b2612cb747a26bbc0031`, `DENV2` `6a888ca47827069e5a7e90b1ed850417`, `DENV3` `1647da217ba5f6e38f7720ba42bfbc4f`, `DENV4` `5a21ac40a220b063bbbe86896f4229f8`).
- TODO: record the source accessions of the DENV1 to DENV4 reference sequences.

### `samples/positive_control_*` and `samplesheet/samplesheet_synthetic_measles_testdata.csv`

25,000 read pairs each from SRA runs [SRR31126977](https://www.ncbi.nlm.nih.gov/sra/SRR31126977) (`positive_control_1`) and [SRR31126960](https://www.ncbi.nlm.nih.gov/sra/SRR31126960) (`positive_control_2`); no simulated reads. No current viralrecon test uses them. TODO: confirm their purpose or remove them.

### Data for the FU-7 and P-6 tests

None was added: the `ivar_variants_to_vcf` module test writes its inputs in the test, and the `REFERENCE_SELECTION` subworkflow test uses the co-infection data above plus 200 random reads that the test writes.

## Public Domain Standard Notice

This repository constitutes a work of the United States Government and is not
subject to domestic copyright protection under 17 USC § 105. This repository is in
the public domain within the United States, and copyright and related rights in
the work worldwide are waived through the [CC0 1.0 Universal public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/).
All contributions to this repository will be released under the CC0 dedication. By
submitting a pull request you are agreeing to comply with this waiver of
copyright interest.

## License Standard Notice

The repository utilizes code licensed under the terms of the Apache Software
License and therefore is licensed under ASL v2 or later.

This source code in this repository is free: you can redistribute it and/or modify it under
the terms of the Apache Software License version 2, or (at your option) any
later version.

This source code in this repository is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the Apache Software License for more details.

You should have received a copy of the Apache Software License along with this
program. If not, see http://www.apache.org/licenses/LICENSE-2.0.html

The source code forked from other open source projects will inherit its license.

## Privacy Standard Notice

This repository contains only non-sensitive, publicly available data and
information. All material and community participation is covered by the
[Disclaimer](DISCLAIMER.md)
and [Code of Conduct](code-of-conduct.md).
For more information about CDC's privacy policy, please visit [http://www.cdc.gov/other/privacy.html](https://www.cdc.gov/other/privacy.html).

## Contributing Standard Notice

Anyone is encouraged to contribute to the repository by [forking](https://help.github.com/articles/fork-a-repo)
and submitting a pull request. (If you are new to GitHub, you might start with a
[basic tutorial](https://help.github.com/articles/set-up-git).) By contributing
to this project, you grant a world-wide, royalty-free, perpetual, irrevocable,
non-exclusive, transferable license to all users under the terms of the
[Apache Software License v2](http://www.apache.org/licenses/LICENSE-2.0.html) or
later.

All comments, messages, pull requests, and other submissions received through
CDC including this GitHub page may be subject to applicable federal law, including but not limited to the Federal Records Act, and may be archived. Learn more at [http://www.cdc.gov/other/privacy.html](http://www.cdc.gov/other/privacy.html).

## Records Management Standard Notice

This repository is not a source of government records, but is a copy to increase
collaboration and collaborative potential. All government records will be
published through the [CDC web site](http://www.cdc.gov).

## Additional Standard Notices

Please refer to [CDC's Template Repository](https://github.com/CDCgov/template) for more information about [contributing to this repository](https://github.com/CDCgov/template/blob/main/CONTRIBUTING.md), [public domain notices and disclaimers](https://github.com/CDCgov/template/blob/main/DISCLAIMER.md), and [code of conduct](https://github.com/CDCgov/template/blob/main/code-of-conduct.md).