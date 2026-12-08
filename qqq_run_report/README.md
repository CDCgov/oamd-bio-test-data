# qqq run-report fixtures

Inputs for the nf-test of qqq's `QQQ_RUN_REPORT` module
(`modules/local/qqq_run_report/tests/main.nf.test` in cdcent/oamd-bio-qqq), which runs
`bin/qqq_run_report.py`. Each directory is the module's two inputs for one test case: a
`manifest.json`, the JSON the workflow writes (run metadata, settings, and one record per
tool report and published file), and the tool reports it names by file name. The test reads
them through `params.pipelines_testdata_base_path` as
`<base>/qqq-1.0.0/qqq_run_report/<path>`, and lists every file by name, since a URL cannot
be globbed. Until 2026-12-08 they were committed in the qqq repository under
`modules/local/qqq_run_report/tests/fixtures/` (moved by SMA-250, PR #97 review QQQ-26); the
files are byte-identical to the last committed copies.

| path | what it is |
| --- | --- |
| `./` (top level) | A two-sample run: `sampleA_illumina`, paired-end, fastp -> bbduk -> deacon -> rasusa; `sampleB_nanopore`, single-end, fastplong -> bbduk (removes nothing, no bbduk log) -> deacon (removes everything) -> rasusa. fastp/fastplong JSON trimmed from `-profile test` reports; bbduk, deacon and `.md5` files synthetic. |
| `boundaries/` | sampleA's fastp report with one read removed in a million, for the `<0.01 %` display. |
| `legacy/` | The top-level run in the step order qqq used before rRNA depletion moved ahead of host removal, with a manifest that has no `step_order`. |
| `multiversion/` | The top-level manifest with a tool reported at two versions. |
| `reordered/` | The top-level manifest with its records in reverse order. |
| `scrubber/` | The top-level run with the SRA Human Read Scrubber as the dehoster. |
| `realrun/hostile/` | The run report's inputs from a real `-profile test --dehoster hostile` run. |
| `realrun/empty/` | `realrun/hostile/test_illumina.json` as an empty host report. |
| `realrun/none/` | From a real `--dehoster none` run with one empty sample. |
| `realrun/bam/` | From a real BAM-input run with `--keep_orphan_reads`. |
| `realrun/bam_skip_fastp/` | From a real BAM-input run with `--skip_fastp --dehoster none` (manifest only: no tool wrote a report). |

The `realrun/` files have machine paths replaced, and their fastp/fastplong reports are trimmed
to the keys the script reads (ph-core review F-30). Their reads came from nf-core/test-datasets
(MIT License) and from this branch's `bam_input/`.

## License

The synthetic files are CC0, like this repository. The files derived from tool reports on
nf-core/test-datasets reads carry no sequence data, only counts and settings; the reads they
describe are from nf-core/test-datasets, MIT License
(<https://github.com/nf-core/test-datasets/blob/master/LICENSE>).
