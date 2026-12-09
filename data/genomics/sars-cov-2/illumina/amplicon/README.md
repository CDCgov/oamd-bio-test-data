# SARS-CoV-2 amplicon reads

- `sample1_R1.fastq.gz`: read 1 of nf-core/test-datasets
  `illumina/amplicon/sample1_R1.fastq.gz` at commit
  `5f09ab078a7459db38c1ec86712a98d369cf7863` (the viralrecon test data), byte-identical
  (md5 `6ba5b8fdbace62706c792e4e2b6d0109`, 3,356,344 bytes). The amd-ph-core `hostile/clean`,
  `fastq_dehost`, `fastq_trim_merge` and `qqq_read_prep` tests use it as their long-read
  input; they used to fetch it from that commit by URL, and now read it here through
  `params.modules_testdata_base_path` (SMA-250, qqq PR #97 review QQQ-26).

## License

nf-core/test-datasets is under the MIT License
(<https://github.com/nf-core/test-datasets/blob/master/LICENSE>), which applies to this copy.
