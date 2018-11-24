## CMD\<partition>
Given a large noisy fasta-reads, CMD\<partition> performs error correction, and partitions the reads into multiple components. **Every component has an index**. Each component is a kmer file plus a list of reads file. For each component, a kmer file is placed under **output_path/components_kmer**, which holds all error-corrected kmer; a list of read files is placed under **output_path/components_reads**, which selectively include original input reads for multibridging on the de-bruijn graph. Reads can contain erroneous kmer, error-corrected kmer file is a subset of kmer in the reads files.


For single-ended reads
```
./Shannon_RNASeq_Cpp partition -l read_length -s path_to_single_ended_read -o output_path
```

For paired-end reads
```
./Shannon_RNASeq_Cpp partition -i read_length_p1 read_length_p2 -p path_to_pair_ended_read_1 path_to_pair_ended_read_2 -o output_dir
```


### More Details on error correction and partition
Contig are formed by extending high occurrence kmer from left and right side. Whenever a new contig is formed, Shannon 
locates the most similar previously accepted contig by counting a number of common r-mer (r<k). Then the number of common bases between the new and the most similar contigs are compared to decide if we keep the new contig. Every kmer is only used once, so each kmer only has one correponding contig.

After contig constructions step, graphs are built with each node representing a contig. Every edge in the graph represents a number of common (k-1)mer between any two contig nodes. If there is 0 common (k-1)mer between two contigs, then edge is added. After graph constructions, nodes coming from related gene are grouped together. Usually there are components with large size and dense connection, so a Graph partition software (METIS) is applied to graph to make the graph have reasonable size for computer to process. We call each connected graph after partition a component.

### How output, error corrected kmer and reads files, are generated for each component
After partitioning, each component is a connected graph made of contigs nodes. So The output kmer file is made of all kmer from these contigs nodes. You can check the actual "contig" file under output directory. "contig_filtered.fasta" is a subset of "contig" file, representing trusted contigs, and these transcript also goes into final output.

Each component has a list of read files, which are simply a partition from the original input file. All read are assigned based on majority component voting. It is done by sampling n kmers from the read, and since each kmer has unique contig mapping, a read is assigned based on contig voting.