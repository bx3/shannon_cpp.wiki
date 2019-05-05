## Get Shannon
**Shannon Cpp RNA seq** is supported on Linux OS (not Mac OS or Windows), and has been tested on Ubuntu 16.04 and Centos 7.3. 

1. To get software, first clone the repo to your desired directory 
```
git clone https://github.com/bx3/Shannon_Cpp_RNA_seq.git your_path_to_Shannon_dir

where you specify **your_path_to_Shannon_dir**
```


2. If you want to use an pre-compiled binary, follow step 3 and 4; If you want to compile Shannon on local machine, go to 
[Compile Shannon](#Compile-Shannon)

3. Then download the latest binary file, **Shannon_RNASeq_Cpp**, from [release](https://github.com/bx3/Shannon_Cpp_RNA_seq/releases)

4. make sure **Shannon_RNASeq_Cpp** is executable, and save it to the cloned directory ,by using the following command
```
chmod +x Shannon_RNASeq_Cpp
mv Shannon_RNASeq_Cpp your_path_to_Shannon_dir
```

You still need to install Jellyfish as an addition requirement
***

### Get one additional software 
#### Jellyfish (skip this part if already have Jellyfish 2) 
* Obtaining a jellyfish version 2.2.10 release, https://github.com/gmarcais/Jellyfish/releases/download/v2.2.10/jellyfish-2.2.10.tar.gz, or any higher version, then extract and 

```
tar -xzvf jellyfish-2.2.10.tar.gz
cd jellyfish-2.2.10/

./configure
make
sudo make install
```
After installing jellyfish, test if it is callable at any directories by typing 
```
jellyfish
```
on the command line, and it should show the following
```
Too few arguments
Usage: jellyfish <cmd> [options] arg...
Where <cmd> is one of: count, bc, info, stats, histo, dump, merge, query, cite, mem, jf.
Options:
  --version        Display version
  --help           Display this message
```

If you see error like following
```
jellyfish: error while loading shared libraries: libjellyfish-2.0.so.2: cannot open shared object file: No such file or directory
```
Jellyfish complains that it cannot find the location for a shared library, you can fix by opening the **~/.profile**

Then add the following line to the end of the file
```
LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/lib"
```

Then save it and run 
```
source ~/.profile
```

If you cannot find **~/.profile**, you can save it to **~/.bashrc**

You can refer to Jellyfish [main website](http://www.genome.umd.edu/jellyfish.html) for more info

***
### Test Shannon<a id="Test-Shannon"></a>
After getting both Jellyfish and Shannon,

User can test if Shannon runs properly
```
cd your_path_to_Shannon_dir/analysis
./validate_installation.py
```

If everything is installed correctly, you should see the following messages in the terminal:
```
('Shannon reconstructed transcriptomes for', '../sample/sample_output/single_out/reconstructed_seq.fasta')
************************************
Shannon passes: for single end reads
************************************
('Shannon reconstructed transcriptomes for', '../sample/sample_output/paired_out/reconstructed_seq.fasta')
************************************
Shannon passes: for paired end reads
```

Done this page!

***

## Compile Shannon (skip this part if use binary file)<a id="Compile-Shannon"></a>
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
* Rcorrector -- https://github.com/mourisl/Rcorrector
    * git clone https://github.com/mourisl/rcorrector.git
    * cd Rcorrector
    * make

### Compiling
After all, go to the main directory containing CMakeList.txt
```
    cmake .
    make
```

Done Installation! you can go to the [Test Shannon](#Test-Shannon)

