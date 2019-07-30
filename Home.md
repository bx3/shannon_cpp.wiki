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
| Supporting OS | Linux (tested on Ubuntu 16.04 and Centos 7.3), not Mac OS or Windows |
| Dependency    | [Jellyfish v2.0](http://www.genome.umd.edu/jellyfish.html) (v1.0 may incur error) |
| Current Version | 0.1.0 [release](https://github.com/bx3/Shannon_Cpp_RNA_seq/releases) |



To do a quick installation, you can follow below steps. For details, please see wiki [Download](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Download).

**First Step: install Jellyfish dependency.**

1. Find link of latest Jellyfish binary [release v2.0](https://github.com/gmarcais/Jellyfish/releases) and download it.
```
wget /link/to/jellyfish-linux
```
2. Rename Jellyfish and make it executable.
```
mv jellyfish-linux jellyfish
chmod +x jellyfish
```
3. Move Jellyfish to a target directory.
```
mv jellyfish /path/to/jellyfish/dir/
```
4. Add Jellyfish to system environment, and update environment.
```
echo "export PATH=\"/path/to/jellyfish/dir/:\$PATH\"" >> ~/.profile
source ~/.profile
```
_You shall replace above ```/link/to/jellyfish-linux```, ```/path/to/jellyfish/dir/``` with actual link or path._

**Second step: setup Shannon.**

1. Clone repo to a target directory:
```
git clone https://github.com/bx3/Shannon_Cpp_RNA_seq.git /path/to/shannon/dir/
```
2. Find link of latest binary [release](https://github.com/bx3/Shannon_Cpp_RNA_seq/releases) and download it:
```
wget /link/to/Shannon_RNASeq_Cpp
```
3. Make binary executable, move it to target directory:
```
chmod +x Shannon_RNASeq_Cpp
mv Shannon_RNASeq_Cpp /path/to/shannon/dir/
```
4. You may also add Shannon to system environment so it can be called elsewhere.
```
echo "export PATH=\"/path/to/shannon/dir/:\$PATH\"" >> ~/.profile
source ~/.profile
```
5. You need to add environmental variable **SHANNON_RNA_SEQ_PATH** to your shell, for running the default Rcorrector software, by adding the following line into the file **~/.profile**
```
export SHANNON_RNA_SEQ_PATH="/path/to/shannon/dir/"
```
then run 
```
source ~/.profile
```
then 
```
cd Rcorrector & make
```
_You shall replace above```/path/to/shannon/dir/```, ```/link/to/Shannon_RNASeq_Cpp``` with actual path or link._

**Last step: verify installation.**

1. Go to Shannon's analysis directory and verify installation.
```
cd /path/to/shannon/dir/analysis/
python validate_installation.py
```
2. If things are setup correctly, you will see running screen messages ending with:
```
(Shannon reconstructed transcriptomes for, ../sample/sample_output/single_out/reconstructed_seq.fasta)
************************************
Shannon passes: for single end reads
************************************
(Shannon reconstructed transcriptomes for, ../sample/sample_output/paired_out/reconstructed_seq.fasta)
************************************
Shannon passes: for paired end reads
```
_You shall replace above```/path/to/shannon/dir/``` with actual path._



---

### Input <a id='input'></a>

Shannon supports single-end, pair-end, with **Fasta (single-line)** format.

**Fasta (multi-line)** should be converted to Fasta (single-line) with command:
```
awk '/^>/ {printf("\n%s\n",$0);next; } { printf("%s",$0);} END {printf("\n");}' < INFILE.fasta | tail -n +2 > OUTFILE.fasta
```
For example, ```INFILE.fasta``` looks like:
```
>uc001ytf.1_e_0_chr15_20488136
CTCAGCACAGACCCGGGGGACACAGCGAAGGCAGAGCAG
CGTTCTCCTCAGCACAGACCTTGGGAGCACTGCATCGCT
```
and ```OUTFILE.fasta``` looks like:
```
>uc001ytf.1_e_0_chr15_20488136
CTCAGCACAGACCCGGGGGACACAGCGAAGGCAGAGCAGCGTTCTCCTCAGCACAGACCTTGGGAGCACTGCATCGCT
```

**Fastq** should be converted to fasta with [command](https://isugenomics.github.io/bioinformatics-workbook/dataWrangling/fastaq-manipulations/converting-fastq-format-to-fasta):

```
sed -n '1~4s/^@/>/p;2~4p' INFILE.fastq > OUTFILE.fasta
```
_You shall replace above ```INFILE.fasta```,```INFILE.fastq```, ```OUTFILE.fasta``` with actual paths._

Please refer to wiki [Input Requirement](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Input-requirement) for details.



---

### Quick Run <a id='start'></a>

Shannon supports single-end, pair-end read input. Use following commands to call the entire Shannon pipeline. See wiki [Shannon Command](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Shannon-Command) for brief algorithmic introduction and advanced usage. By default, Shannon runs a software, Rcorrector, as an initial step for error correction. User can turn it off by '--pre_correct_read false'.

1. For **single-end** reads:
```
Shannon_RNASeq_Cpp shannon -l max_read_length -s /path/to/reads -o /path/to/out/dir [options]
```
_You shall replace above ```max_read_length```,```/path/to/reads``` ,```/path/to/out/dir``` etc with actual paths._

2. For **paired-end** reads:
```
Shannon_RNASeq_Cpp shannon -i max_read_length_1 max_read_length_2 -p /path/to/reads1 /path/to/reads2 -o /path/to/out/dir [options]
```
_You shall replace above ```max_read_length_1 or _2```,```/path/to/reads1 or 2```,```/path/to/out/dir``` etc with actual paths._



To understand the arguments above, we have:



1. **Required arguments** 

| Argument | Description |
| -------- | ------------ |
|**-l** |Specifies the maximal length among all reads for single-end reads. It is used for efficient read access using an array. Any reads with higher length are truncated, and reads with insufficient length will have padding in the end, so they don't lose any information. If input reads have been preprocessed and trimmed, it is safe to set **-l** to the raw length before pre-processing.|
|**-i**| Specifies the respective maximal read lengths for pair-end reads. Similarly as **-l** used for single-end reads. |
|**-o**|Specifies the output directory path. When processing a reads input for the first time, it is suggested to set the output directory to be non-existant. However, if a user wants to re-run the assembly with the same reads input but using different parameters, it is fine to use the same output directory. Shannon can automatically detect a previously generated jellyfish file and sorted kmer files. However, if the kmer length is changed, a previously constructed the jellyfish file becomes invalid and a new output directory is needed.|


2. **Optional arguments**

| Argument | Description |
| -------- | ------------ |
|**-t**|Specifies the number of running processes (default is 1).|
|**-m**|Specifies max amount of memory allowed in the multi-bridge step to avoid memory overflow (default is 100G). Memory values can be indicated using number of bytes (e.g. '1234'), or using a number with units (1k,1M,1G,1T). This limit is only effective in the multi-bridge step.|
|**-u** |Default is 4. Sorting a large file consumes a lot of memory, and the linux kernel might silently kill the process if the system is severely out of memory. Set the number to 8 if more than 100G is available. One way to check if the process is silently killed by the system is to check if the file (kmer_unfiltered_sorted) is empty in the output directory.|
|**-g** |Controls the read subsampling for the components partition step (default is 50). It has a great impact on the running speed when input read files are large, since the partitioned reads are later used for multi-bridging. Setting it to 0 disables subsample operation; otherwise a higher **g** tends to keep more reads. For read i, the sampling is based on the formula P_i(KEEP) = min(1, g/mean_kmer_count), if it is not known, using 50-100 to avoid losing too many reads (note it has same interpretation as trinity --normalize_max_read_cov inside in silico part). Shannon does not test all kmers in the read for 'mean_kmer_count', the default is 3 and can be changed with the argument '--read_num_feature'.|



***

### Outputs <a id='output'></a>

The Shannon-assembled transcriptome is stored at ```/path/to/out/dir/reconstructed_seq.fasta```. See wiki [Reconstructed output](https://github.com/bx3/Shannon_Cpp_RNA_seq/wiki/Reconstructed-output) for details.



***

### Acknowledgements<a id='ack'></a>

We would like to thank Professors Sreeram Kannan, Lior Pachter and David Tse for initiating and leading the design and development of the Shannon project.



***








