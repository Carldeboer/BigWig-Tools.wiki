
```
echo "Make a genome-wide CNV map of a set of bigwigs"
findCopyNumber.py  -i example_input_CopyNumber2.txt -o test_MNase4-5_rawPDF -c ~/genomes/sc/20110203_R64/chrom.sizes -x -300 -b 0.001 -s 1 -w

echo "Convert the ploidy map to a binary haploid=0/otherwise=NaN map"
transformBigWig.py -i test_MNase4-5_rawPDF.bw -f ==1,-0.5,log2,+1 -c ~/genomes/sc/20110203_R64/chrom.sizes -o test_MNase4-5_rawPDF_haploid_regions_NaN0.bw


echo "Make a BigWig track where all non-haploid regions are NaN"
combineBigWigs.py -i1 ~/genomes/sc/20110203_R64/Ramachandran_2014_GR/GSM1438798_MnaseSeq_5.bw -i2 test_MNase4-5_rawPDF_haploid_regions_NaN0.bw -f "+" -c ~/genomes/sc/20110203_R64/chrom.sizes -o GSM1438798_MnaseSeq_5_only_haploid_regions.bw

echo "now perform a PCA on this and other data"


echo "Input file used:"
cat 
```
```

```