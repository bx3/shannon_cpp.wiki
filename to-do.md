1. faster error correction: contig construction by extending kmers is the biggest bottleneck in the current implementation, and it takes more than half of the processing time; I find that Inchworm from Trinity has a similar code blocks working on this part, which uses parallelism with 6 threads. Although it does not adhere to the rule of only concatenating highest abundance kmers to contigs, it achieves a great speedup. I tested that Trinity's inchworm output worked fine to Shannon, and also I have some idea to try a different implementation, some initial work has been done, I guess I can release it on March, 2019.

2. better find-reps module

3. Better read partition module, I think a supervised learning method would work