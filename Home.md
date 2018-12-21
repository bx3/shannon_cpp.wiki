# Shannon: de novo RNA-seq assembly 

This is a **C++** implementation of the program **Shannon**, which is described in [Shannon: An Information-Optimal de Novo RNA-Seq Assembler](https://www.biorxiv.org/content/early/2016/02/09/039230).  A prototype **python** implementation can be found at *http://sreeramkannan.github.io/Shannon/*. This C++ version, which deprecates the previous version, significantly improves both time and memory efficiency by an order of magnitude.

***


Follow [Download](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Download) sidebar on the right to get Shannon


***


To prepare data for running see [Input Requirement](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Input-requirement)

***

Run Shannon on **single-ended** data with
```
./Shannon_RNASeq_Cpp shannon -l read_length -s path_to_single_ended_read -o output_path -t 1 -g 50 -m 100G -u 4
```



Run Shannon on **paired-ended** data with
```
./Shannon_RNASeq_Cpp shannon -i read_length_1 read_length_2 -p path_to_pair_ended_read_1 path_to_pair_ended_read_2 -o output_dir -t 1 -g 50 -m 100G -u 4
```

See [important argument](#important-argument) for command line instructions

find output transcriptome at "output_dir/reconstructed_seq.fasta", for more detail see [Reconstructed output](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Reconstructed-output)



***

For a brief algorithmic introduction see[Shannon Command](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Shannon-Command) 

***

## important argument<a id="important-argument"></a>

**-t** specifies the number of running processes (1 thread per process).

**-m** specifies max amount of memory allowed for Shannon in the multi-bridge step to prevent crushing due to memory overflow. Memory values can be indicated using number of bytes (e.g. '1234'), or using a number with units (1k,1M,1G,1T). This memory limit is only effective in the multi-bridge step by managing the number of working processes to prevent too many of them running at the same time.

**-u** Sorting a large file consumes a lot of memory, and the linux kernel might silently kill the process if the system is severely out of memory. Set the number to 8 if more than 100G is available. One way to check if the process is silently killed by the system is to check if the file (kmer_unfiltered_sorted) is empty in the output directory.


**-g** controls the read subsampling for the components partition step. It has a great impact on the running speed when input read files are large, since the partitioned reads are later used for multi-bridging. Setting it to 0 disables subsample operation; otherwise a higher **g** tends to keep more reads. For read i, the sampling is based on the formula P_i(KEEP) = min(1, g/mean_kmer_count), if it is not known, using 50-100 to avoid losing too many reads (note it has same interpretation as trinity --normalize_max_read_cov inside in silico part). Shannon does not test all kmers in the read for 'mean_kmer_count', the default is 3 and can be changed with the argument '--read_num_feature'.

**-l** specifies the maximal length among all reads; it is used for efficient read access using an array. Any reads with higher length are truncated, and reads with insufficient length will have padding in the end, so they don't lose any information. If input reads have been preprocessed and trimmed, it is safe to set **-l** to the raw length before pre-processing.

**-i** similarly for paired-end input. 

**-o** When processing a fasta file for the first time, it is suggested to set the output_path to a non-existant new directory while working with command line. However, if a user wants to re-run the assembly with the same input file but different parameters, it is fine to use the same output directory. Shannon can automatically detect a previously generated jellyfish file and sorted kmer files. However, if the kmer length is changed, a previously constructed the jellyfish file becomes invalid and a new output directory is needed.


***

Version: 0.1.0

***

Author: Bowen Xue

***

Acknowledgements: Sreeram Kannan, Lior Pachter and David Tse

***

License: [GPL 3.0](https://www.gnu.org/licenses/gpl-3.0-standalone.html).






