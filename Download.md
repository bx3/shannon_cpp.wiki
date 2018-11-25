## Get Shannon
**Shannon Cpp RNA seq** is supported for Linux operating system, and has been tested on Ubuntu 16.04 and Centos 7.3. 

To get software, first clone the repo
```
git clone https://github.com/bx3/Shannon_Cpp_RNA_seq.git
```

Then download the latest binary file from release and save it to the cloned directory; OR go to compile installation section in the end.

***

### Get required additional software 
#### Jellyfish (version 2) 
tested on 2.2.9, but any higher 2.x.x would work).

Obtaining a jellyfish version 2.x.x release [here](https://github.com/gmarcais/Jellyfish/releases), then follow installation instructions from [jellyfish](http://www.genome.umd.edu/jellyfish.html)

Jellyfish binary should be callable at any directories by adding it to environmental path. It should be done properly while Jellyfish installation if prefix is not manually configured.

***
### Test Shannon
After Jellyfish is installed, and after obtaining a Shannon binary either by downloading from release or by compiling,

User can run sample test datasets to verify if Shannon runs properly, by taking following step: 
```
cd analysis
./validate_installation.py
```

If Shannon runs properly, you should see the following in the terminal:
```
('Shannon reconstructed transcriptomes for', '../sample/sample_output/single_out/reconstructed_seq.fasta')
************************************
Shannon passes: for single end reads
************************************
('Shannon reconstructed transcriptomes for', '../sample/sample_output/paired_out/reconstructed_seq.fasta')
************************************
Shannon passes: for paired end reads
```

./validate_installation.py needs python 2, which you can install using
```
sudo apt install python2.7 python-pip
```


***

## Compiling Shannon (skip the rest if want to use binary file)
* install python
    * sudo apt install python2.7 python-pip
* Install METIS
	* sudo apt-get install libmetis-dev
	* OR follow instructions from [METIS](http://glaros.dtc.umn.edu/gkhome/metis/metis/download) .
* Install cmake
	* sudo apt-get install cmake



* Install boost library
    * follow instruction from [[http://www.boost.org/doc/libs/1_66_0/more/getting_started/unix-variants.html][boost]], section 1 and 5.1 gives detail of easy installation 
    * ~~sudo apt-get install libboost-all-dev~~, since it would install an older version, which would not compile
    * remember to install the non-header part of boost. This implementation needs
        * Boost.ProgramOptions
        * Boost.Filesystem
        * Boost.System

* Install glpk 	
	*  install version 4.62 or higher, follow instructions from [GLPK](https://en.wikibooks.org/wiki/GLPK/Linux_OS)
	*  ~~sudo apt-get install libglpk-dev~~, since it would install an older version, which gives error
* Install google sparsehash
	* follow instructions from [google sparsehash](https://github.com/sparsehash/sparsehash)
* hopscotch -- https://github.com/Tessil/hopscotch-map (already included in the repo, no action needed)
* Download sparsepp -- https://github.com/greg7mdp/sparsepp
	* download from link above, extract and place the whole files in the directory where CMakeLists.txt resides
* Syrupy -- https://github.com/jeetsukumaran/Syrupy
    * used for memory profiling
    * No action needed, already included

### Compiling
After all, go to the main directory containing CMakeList.txt
```
    cmake .
    make
```

