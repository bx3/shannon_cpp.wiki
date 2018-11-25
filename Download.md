## Get Shannon
**Shannon Cpp RNA seq** is supported on Linux OS (not Mac OS or Windows), and has been tested on Ubuntu 16.04 and Centos 7.3. 

1. To get software, first clone the repo to your desired directory 
```
git clone https://github.com/bx3/Shannon_Cpp_RNA_seq.git path_to_your_dir

where you specify **path_to_your_dir**
```


2. If you want to use an pre-compiled binary, follow step 3 and 4; If you want to compile Shannon on local machine, go to [Compile Shannon](#Compile-Shannon-(skip-this-part-if-use-binary-file))

3. Then download the latest binary file, **Shannon_Cpp_RNA_seq**, from [release](https://github.com/bx3/Shannon_Cpp_RNA_seq/releases)

4. make sure **Shannon_Cpp_RNA_seq** is executable, and save it to the cloned directory ,by using the following command
```
chmod +x Shannon_Cpp_RNA_seq 
mv Shannon_Cpp_RNA_seq path_to_your_dir
```

You still need to install Jellyfish as an addition requirement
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

## Compile Shannon (skip this part if use binary file)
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

