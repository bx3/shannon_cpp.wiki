# Shannon C++ RNA sequencing

This is a **C++** implementatin for the work **ShannonRNA: an Information-Optimal de Novo RNA-Seq Assembler**.  A **python** implementation can be found at *http://sreeramkannan.github.io/Shannon/*, which served as a foundation for the current **C++** implementation. However, this C++ version significantly improves both time and memory efficiency, roughly 10x, so you would prefer using this one.

***


Following [Download](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Download) sidebar on the right to obtain **binary** or **install Shannon**


***

Use [Shannon Command](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Shannon-Command) sidebar on the right for a brief algorithmic introduction on this pipeline. For a quick start, see below


***

Use [Input Requirement](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Input-requirement) on the sidebar to prepare the data for the run.

***



Run Shannon on **single-ended** data to reconstruct RNA seq
```
./Shannon_RNASeq_Cpp shannon -l read_length -s path_to_single_ended_read -o output_path -t 1 -g 50 -m 100G -u 4
```



Run Shannon on **paired-ended** data to reconstruct RNA seq
```
./Shannon_RNASeq_Cpp shannon -i read_length_1 read_length_2 -p path_to_pair_ended_read_1 path_to_pair_ended_read_2 -o output_dir -t 1 -g 50 -m 100G -u 4

```

***

See [Reconstructed output](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Reconstructed-output) sidebar to understand the output transcriptome at "output_dir/reconstructed_seq.fasta".

Checkout other usages on the sidebar.

***


## important argument explained

**-t** specifies the number of running processes (1 threads per process).

**-m** specifies max amount of memory allowed for Shannon in the multi-bridge step to prevent crushing due to memory overflow. User can indicate the memory value using number of byte (like '1234'), or using a number with unit (1k,1M,1G,1T). Notice, this memory limit is only effective in the multi-bridge step by managing the number of working processes to prevent too many of them running at the same time.

**-u** specifies number of parallel within the linux sort function. Sorting a large file consumes a lot of memory, and linux kernel migth silently kill the process if the system is severely out of memory. Set the number to 8 if more than 100G is available. One way to check if the process is silently killed by system is to check if the file (kmer_unfiltered_sorted) is empty in the output directory.


**-g** controls the read subsampling at components partition step. It has a great impact on the running speed when input read files are large, since the partitioned reads are later used for multibridging. Setting it to 0 disables subsample operation; otherwise a higher **g** tends to keep more reads. For read i, the sampling is based on the formula P_i(KEEP) = min(1, g/mean_kmer_count), if it is not known, using 50-100 to avoid lossing too much reads (note it has same interpretation as trinity --normalize_max_read_cov inside in silico part). Shannon does not test all kmer in the read for 'mean_kmer_count', the default is 3, user can change it with argument '--read_num_feature'.

**-l** specifies the maximal length among all read, it is used for efficient read access using an array, as an indexing parameter. Any reads with higher length are truncated, and reads with insufficient length will have padding in the end, so they don't lose any information. If input reads have been preprocessed and trimmed, it is safe to set **-l** to the raw length before pre-processing.

**-i** similarly for paired-end input. 

**-o** When processing a fasta file for the first time, it is suggested to set the output_path to a non-existant new directory while working with command line. However, if a user wants to re-run the assembly with the same input file but different parameters, it is fine to use the same output directory, Shannon can automatically detect previously generated jellyfish file and sorted kmer file and load them. However, when kmer length is the changed parameter, the jellyfish file becomes invalid and hence a new output directory is needed.


***

Version: 0.1.0

***

Author: Bowen Xue

***

Acknowledgements: Sreeram Kannon

***

License: [GPL 3.0](https://www.gnu.org/licenses/gpl-3.0-standalone.html).






