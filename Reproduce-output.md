User can set Shannon to reproduce the same output given a dataset by setting a seed(--random_seed) for all random number generator inside the program, for example,
```
./Shannon_RNASeq_Cpp shannon -l read_length -s path_to_single_ended_read -o output_path -t 1 -g 50 -m 100G -u 4 --random_seed 31
```
* Setting random_seed=0 to allow randomness

It is tested that setting one random_seed for both Centos7.6 and Ubuntu 16.04 can produce the same output transcriptome for one dataset.