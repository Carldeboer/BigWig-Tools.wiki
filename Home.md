Here are brief descriptions on how to install and use these tools

### Requirements:
* Python (2.7)
* The following python packages: numpy, scipy, sklearn, matplotlib, bx.bbi/bx.intervals, itertools, argparse, probably others...
* wigToBigWig from Kent tools (UCSC)
* chrom.sizes for any genome you plan on working with (see UCSC for format and how to make)
* 

### Installation:
Regretfully, I haven't gotten around to making this easy.  That said, once you have fulfilled the requirements above, it should only take a few minutes to install.

1. Download the package (git clone https://github.com/Carldeboer/BigWig-Tools)
1. find out the path to your python (2.7 version)
1. Change the shebang lines (line #1, starting with #!) to that path
1. link the scripts to your bin (ln -s ~/path/to/BigWig-Tools/script.py ~/bin/script.py)
1. Link the libraries (MYUTILS.py MYMATH.py, GENOMEDATA.py) to the python lib dir as done for the scripts above
 1. The python lib dir is determined by the environment variable PYTHONPATH, which can be set in your startup script


### Tool usage
Here, I link to help on the usage of each individual tool.

#### Extracting data from bigwigs
* aggregateGenomeData.py:
* profileGenomeData.py: 

#### Performing simple operations on bigwigs:
* combineBigWigs.py: combining bigwigs through some mathematical operation
* transformBigWig.py: performing a mathematical operation on bigwigs (e.g. smoothing, log transform)
* swapChromsomeNamesInBW.py: translate the chromosome names from one reference to another (e.g. chrIV -> chr4)

#### Performing complex tasks on bigwigs:
* decomposeGBTracks.py: decomposing a set of GB tracks using non-negative matrix factorization or principal component analysis
* findCopyNumber.py: identifying regions of probable copy number variation in ChIP or other genome-wide data
* 
