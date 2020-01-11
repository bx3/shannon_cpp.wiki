# Shannon: de novo RNA-seq assembly 

### Contents <a id='contents'></a>

* <a href='#intro'>Introduction</a>  

* <a href='#publication'>Publication</a>  

* <a href='#install'>Installation</a>  

* <a href='#input'>Inputs</a>  

* <a href='#start'>Quick Run</a>

* <a href='#output'>Outputs</a>

* <a href='#ack'>Acknowledgement</a>

---

### Introduction <a id='intro'></a>

Shannon is a novel de novo RNA-Seq assembler designed based on information-theoretic principles. 

We develop its **C++** implementation here, which significantly improves both time and memory efficiency by an order of magnitude than its original (currently deprecated) Python [prototype](http://sreeramkannan.github.io/Shannon/). 

The idea of Shannon has also been extended to a reference-based RNA-Seq assembler called [RefShannon](https://github.com/shunfumao/RefShannon). 



---
### Publication <a id='publication'></a>

If you find Shannon is helpful, we appreciate your citation of its intial [version](https://www.biorxiv.org/content/early/2016/02/09/039230/) first (a more recent version is under preparation):


    Kannan S, Hui J, Mazooji K, Pachter L, Tse D. Shannon: An Information-Optimal de Novo RNA-Seq Assembler. bioRxiv. 2016; doi:10.1101/039230.



---

### Installation <a id='install'></a>

Here is a quick overview of Shannon assembler:

| Content      | Description  |
| ------------- |:------------- |
|Author| Bowen Xue |
|  License  |  [GPL 3.0](https://www.gnu.org/licenses/gpl-3.0-standalone.html) |
| Supporting OS | Linux, (Mac OS is under development) |
| Dependency    | [Bioconda] [Jellyfish v2.0] [Rcorrector] |
| Current Version | 0.4.0 |

#### Quick Bioconda install 
```
conda install shannon_cpp
```
If you don't have bioconda, please follow steps below, which is copied from Bioconda [install](https://bioconda.github.io/user/install.html#install-conda)
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
sh Miniconda3-latest-Linux-x86_64.sh 
```
Then add channels (order is important)
```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```
Then install shannon_cpp
```
conda install shannon_cpp
```
For details, please see wiki [Download](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Download).


---

### Input <a id='input'></a>

Shannon supports single-end, pair-end, with **fasta, fastq, gzipped fasta, gzipped fastq** format.

---

### Quick Run <a id='start'></a>

1. For **single-end** reads:
```
Shannon_RNASeq_Cpp shannon -l max_read_length -s /path/to/reads -o /path/to/out/dir -t 4 -u 2 -g 50 -m 50G --bypass_pre_correct_read
```
_You shall replace above ```max_read_length```,```/path/to/reads``` ,```/path/to/out/dir``` etc with actual paths._

2. For **paired-end** reads:
```
Shannon_RNASeq_Cpp shannon -i max_read_length_1 max_read_length_2 -p /path/to/reads1 /path/to/reads2 -o /path/to/out/dir -t 4 -u 2 -g 50 --random_seed 31 -m 50G --bypass_pre_correct_read
```
_You shall replace above ```max_read_length_1 or _2```,```/path/to/reads1 or 2```,```/path/to/out/dir``` etc with actual paths._

3. For **single-end and paired-end** reads:
```
Shannon_RNASeq_Cpp shannon -l max_read_length -s /path/to/reads -i max_read_length_1 max_read_length_2 -p /path/to/reads1 /path/to/reads2 -o /path/to/out/dir -t 4 -u 2 -g 50 --random_seed 31 -m 50G --bypass_pre_correct_read
```


To understand the arguments above, we have:


1. **Required arguments** 

| Argument | Description |
| -------- | ------------ |
|**-l** |Specifies the maximal length among all reads for single-end reads. It is used for efficient read access using an array. Any reads with higher length are truncated, and reads with insufficient length will have padding in the end, so they don't lose any information. If input reads have been preprocessed and trimmed, it is safe to set **-l** to the raw length before pre-processing.|
|**-s** | Path to single-end reads
|**-i**| Specifies the respective maximal read lengths for pair-end reads. Similarly as **-l** used for single-end reads. |
|**-p** | Paths to paired-end reads
|**-o**|Specifies the output directory path. When processing a reads input for the first time, it is suggested to set the output directory to be non-existant. However, if a user wants to re-run the assembly with the same reads input but using different parameters, it is fine to use the same output directory. Shannon can automatically detect a previously generated jellyfish file and sorted kmer files. However, if the kmer length is changed, a previously constructed the jellyfish file becomes invalid and a new output directory is needed.|


2. **Optional arguments**

| Argument | Description |
| -------- | ------------ |
|**-t**|Specifies the number of running processes (default is 1).|
|**-m**|Specifies max amount of memory allowed in the multi-bridge step to avoid memory overflow (default is 100G). Memory values can be indicated using number of bytes (e.g. '1234'), or using a number with units (1k,1M,1G,1T). This limit is only effective in the multi-bridge step.|
|**-u** |Default is 4. Sorting a large file consumes a lot of memory, and the linux kernel might silently kill the process if the system is severely out of memory. Set the number to 8 if more than 100G is available. One way to check if the process is silently killed by the system is to check if the file (kmer_unfiltered_sorted) is empty in the output directory.|
|**-g** |Controls the read subsampling for the components partition step (default is 50). It has a great impact on the running speed when input read files are large, since the partitioned reads are later used for multi-bridging. Setting it to 0 disables subsample operation; otherwise a higher **g** tends to keep more reads. For read i, the sampling is based on the formula P_i(KEEP) = min(1, g/mean_kmer_count), if it is not known, using 50-100 to avoid losing too many reads (note it has same interpretation as trinity --normalize_max_read_cov inside in silico part). Shannon does not test all kmers in the read for 'mean_kmer_count', the default is 3 and can be changed with the argument '--read_num_feature'.|
|**-e** | minimal reconstructed output length, discard the transcripts less than this number (default=200)|
|**--bypass_pre_correct_read** | Rcorrector, an initial step for error correction, user can turn it off by adding this argument, if input is already treated.

See wiki [Shannon Command](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Shannon-Command) for brief algorithmic introduction and advanced usage. By default, Shannon runs a software, Rcorrector, as an initial step for error correction. User can turn it off by 'bypass_pre_correct_read'.
***

### Outputs <a id='output'></a>

The Shannon-assembled transcriptome is stored at ```/path/to/out/dir/reconstructed_seq.fasta```. See wiki [Reconstructed output](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Reconstructed-output) for details.



***

### Acknowledgements<a id='ack'></a>

We would like to thank Professors Sreeram Kannan, Lior Pachter and David Tse for initiating and leading the design and development of the Shannon project.



***








