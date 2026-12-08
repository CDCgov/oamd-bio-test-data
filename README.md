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
## The `qqq-1.0.0` branch

Test data for cdcent/oamd-bio-qqq 1.0.x. qqq's tests reach it through
`params.pipelines_testdata_base_path` (`https://raw.githubusercontent.com/CDCgov/oamd-bio-test-data`)
joined with `/qqq-1.0.0/...`, or through the URLs in qqq's `conf/test*.config`,
`tests/*.config` and `assets/samplesheet_test_bam*.csv`. Each directory has a README with
sources, build commands and license.

| directory | what it is | used by | built from (upstream file -> processing step) |
| --- | --- | --- | --- |
| `bam_input/` | BAM fixtures and the FASTQ each was built from | qqq's BAM-input pipeline tests (`assets/samplesheet_test_bam*.csv`) | nf-core/test-datasets `modules` `genomics/homo_sapiens/illumina/fastq/test_{1,2}.fastq.gz`, `test2_1.fastq.gz`, `genomics/homo_sapiens/genome/chr21/sequence/genome.fasta` and `5f09ab0...` `illumina/amplicon/sample1_R1.fastq.gz` -> first 2,000 reads or pairs -> `samtools import` / minimap2 (`make_bams.sh`) |
| `references/sarscov2_genome.k31w15.idx` | deacon index | the default (`--dehoster deacon`) pipeline tests | nf-core/test-datasets `genomics/sarscov2/genome/genome.fasta` -> `deacon index build` (k31, w15) |
| `references/hostile/sarscov2_genome/` | bowtie2 and minimap2 indexes, hostile's layout | the `--dehoster hostile` pipeline tests | the same `genome.fasta` -> `bowtie2-build`, `minimap2 -x map-ont -d` |
| `references/sarscov2_genome.w32.db` | SRA Human Read Scrubber STAT database | the `--dehoster sra_scrubber` pipeline test | the same `genome.fasta` -> `build_index_of_each_file` (k32, w32) |
| `qqq_run_report/` | the `QQQ_RUN_REPORT` module's manifests and tool reports | `modules/local/qqq_run_report/tests/main.nf.test` | tool reports from qqq `-profile test` runs on nf-core/test-datasets reads -> trimmed to the keys the script reads; plus synthetic files |

The derived files are named for what they are (`sarscov2_genome`, the k and w of an index,
`ubam_pe`, `source_pe_1`) rather than for their upstream file plus the processing step: qqq
1.0.0 names them by these paths, so the table above gives each one's upstream file and step
instead of renaming it.

**Licenses.** Data built from nf-core/test-datasets keeps its MIT License
(<https://github.com/nf-core/test-datasets/blob/master/LICENSE>); everything else here is CC0,
like this repository (see below).

**Files also on the `modules` branch.** Twelve files here are byte-identical (same git blob) to
files on `modules`, where the amd-ph-core module and subworkflow tests read them:

| here | on `modules` |
| --- | --- |
| `bam_input/{aligned_pe.sorted.bam,ubam_pe.bam,ubam_pe_orphans.bam,make_bams.sh}` | `data/genomics/eukaryotes/homo_sapiens/bam_input/` (same names) |
| `references/sarscov2_genome.k31w15.idx` | `data/genomics/sars-cov-2/genome/index/deacon/genome.k31w15.idx` |
| `references/hostile/sarscov2_genome/sarscov2_genome.{1,2,3,4,rev.1,rev.2}.bt2` | `data/genomics/sars-cov-2/genome/index/bowtie2/genome.*.bt2` |
| `references/hostile/sarscov2_genome/sarscov2_genome.mmi` | `data/genomics/sars-cov-2/genome/index/minimap2/genome.mmi` |

They stay on both: each pipeline's tests read only their own branch, so qqq 1.0.x's results do
not change when `modules` changes, and hostile needs its index files under one directory and
one basename, which the `modules` layout does not give.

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