## CMD\<find-rep>
CMD\<find-rep> reduces number of outputs by removing redundancy from all reconstructed outputs from Contigs (from partition), reconstructed_seq.fasta_single (collection of single nodes from CMD\<multi-bridge>). reconstructed_seq.fasta_sf (collection of sparse-flow output). One transcript is regarded as redundant compared to the other if difference of two lengths is smaller than some threshold, and both have the same starting r-mer and ending r-mer(r<24).

```
./Shannon_RNASeq_Cpp find-rep --input path_to_input_fasta_file --output output_fasta_path
```