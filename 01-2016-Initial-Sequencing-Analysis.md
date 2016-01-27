This is sequencing data for two projects, run on Illumina MiSeq 2x300 and library prepped using an NEBNext kit.

a) Looking for variable non-microsatellites regions in Pf that can be used for population genetics analysis. In each library, there are 6 windows (2 from var2csa) to test. The libraries are 3D7 (Adapter 1), FCR3 (2), Dd2 (3), V1S (5), and an equal mixture of these (6).

b) Testing possible pooling of DBS before chelex extraction using samples from Tanzania. Jolly extracted and pooled DNA from the same samples three ways - individually, then pool equal amounts of each sample (Adapter 7); extract in pools of 3, then pool equal amounts of each pool (Adapter 8); extract in pools of 10, then pool equal amounts of each pool (Adapter 9). Each of these three libraries includes products for dhps and dhfr (which are what we ultimately want to look at) as well as AMA1, which is more variable and therefore can give us a better idea of whether the variability is preserved across different pooling extraction methods.

# 01/14 - 01/22
## Initial analysis, adapted from my previous microsatellite work (see Repo DeepSequencingMicrosatellites):

* Download one file and run it in FastQC

* The data is already on Kure (/proj/meshnick/HTSF/160108_UNC22_0218_000000000-AL3Y2) but we need to move it out of the HTSF folder and into /proj/meshnick/sequence_reads/. That way it's backed up and we can unzip it, move it, etc.

* Move to BIB6, and unzip. (NOTE: I had to install PEAR on BIB6. To do this, I created a "bin" folder and put the file in there and unzipped it. Then I added pear to my path) (NOTE: the folder for this project is 2016_01_varRegions_DBSpooling).

* Align with PEAR. I used the code `pear -f DRC-GEN-1_XXXXX_L001_R1_001.fastq -r DRC-GEN-1_XXXXX_L001_R2_001.fastq -o PearOutputs/DRC-GEN-1 -c 40` (NOTE: the `-c 40` flag caps the PHRED scores at 40, because otherwise you get PHRED scores up to the 70s in the overlapping part, which messes up SeekDeep later) (NOTE: All sequences are in the Sequences folder and PEAR outputs are in the PearOutputs folder within it - except the junky ones that didn't work which are in a separate PearTests folder)

* Run the extractor program of SeekDeep on the PEAR-assembled files to pull out the different PCR products. 
```
sequenceTools extractor -fastq DRC-GEN-1.assembled.fastq.gz -checkComplement -minLen 50 -maxLen 600 -qualCheck 25 -qualCheckCutOff 0.75 -id varRegions1.id
```

I created new ID files, one for each library. Each ID file contains the gene name (with fake MID#), the forward primer, and the reverse primer (so, for example, one line is 'PfAMA1_MID9     CCATCAGGGAAATGTCCAGT    TTTCCTGCATGTCTTGAACA' Also important to note is that the ID files correspond to what's in the libraries, i.e. MIDs 1/2/3/5/6 have the var regions and MIDs 7-9 have the dhfr, dhps, and AMA1. The ID files are in the IDfiles folder and the extractor folders are in the ExtractorFolders folder
(NOTE: Two of my amplicons, var2csa_210 and PfAMA1, had a ton of reads which would make the next step take forever. SO... based on some modelling by Nick(???), I decided to subset 15000 reads randomly and test those. But I can't just do head because that might introduce bias and it's complicated to do it randomly since the fastq format is 4 lines/sequence. Here's the code I used...
```
awk '{printf("%s",); n++; if(n%4==0) {printf("\n");} else {printf("\t\t");}}' | shuf | head -n 15000 | sed  
's/\t\t/\n/g' | awk '{print  > "var2csa_210_MID1_subset.fastq"}'`
```

* Make some directories. `mkdir var2csa_210 var2csa_543 win_28 win_51 win_55 win_5`

* `mv *_extractor*/var2csa_210*.fastq var2csa_210` (may need to alter based on where the directories are; do this for each amplicon)

* Create some new files called (for example) var2csa_210.tab.txt which looks like this (located in the TABTXTfiles folder):
var2csa_210   var2csa_210_MID1   MID1
var2csa_210   var2csa_210_MID2   MID2
var2csa_210   var2csa_210_MID3   MID3
var2csa_210   var2csa_210_MID4   MID4
var2csa_210   var2csa_210_MID5   MID5

* Make sample directories: `sequenceTools makesampledirectories -file var2csa_210.tab.txt -dout var2csa_210_clustering` (do this for each amplicon)

* Batch. 
```
cd var2csa_543
sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par 
/home/doctors/param_files/illumina_lkmer1 -noHomopolymerWeighting -additionalOut 
../var2csa_543_clustering/locationByIndex/var2csa_543.tab.txt
```

* Process Clusters: 
```
sequenceTools processClusters -fastq output.fastq -par /home/doctors/param_files/strict_nothingAtAll -markChimeras
```

* Make configs within a new config folder under my home directory:
```
sequenceTools genProjectConfig -mainDir 
/home/doctors/2016_01_varRegions_DBSpooling/var2csa_210_subset_clustering/clusters[timestamp] -shortName 
var2csa_210_subset -projectName var2csa_210_subset > /home/doctors/configs/var2csa_210_subset.config
```

* View results:
```
sequenceTools popClusteringViewer -mainDir /home/hathawan/hathaway/SeekDeepPrivate/serverResources -configDir 
/home/doctors/configs -name pcv13 -port 9893
```

Essentially the only ones that looked like they worked were PfAMA1 and var2csa210. The rest had way too many haplotypes it just looked ridiculous, basically looked like it didn't cluster. For the next while I've just concentrated on the Tanzania /DBS pooling part of the project so I'll separate out my next bits of work by amplicon.

# 01/23 - 01/27
## Troubleshooting the Tanzania amplicons

### PfAMA1
PfAMA1 results looked plausible. I learned that the reason why there were so many more reads here was because the amplicon is so much shorter than the other ones. Oops. Jon and Steve T were puzzled by the fact that among 120 samples there were only 7-10 haplotypes so I ran the whole set and got very similar results.

### dhps
As it turns out, the dhps amplicon is 623 bp, and our sequencing run only does 300 bp from either end... which means that PEAR is useless and that there is a 23bp window in the middle that doesn't get covered. It also turns out that neither of the codons we're interested falls in that window - they are both in the second half of the amplicon. So logically I decided to only use reads starting from the reverse primer. 

To do this, I made a new ID file for only dhps, in which the forward and reverse primers were switched. Then I ran the extraction on both R1 and R2 sequencing files with the -noReverse flag and WITHOUT the -checkComplement flag. When I finished the pipeline, most of the haplotypes look real and the first codon (from the end - 581) is well-covered. The second (540) is in an area where a lot of the sequences' quality has fallen off... but some remain.

Of note here is the fact that we're really only interested in SNPs and SeekDeep is meant for more of a holistic approach. Turns out Nick and Christian have developed another program that is meant more for SNPs - where you align the sequences to a reference and look at a certain SNP. So I'm going to try this - hopefully there will be enough reads that make it to 540 to get useful information. If not, we may need to try using different primers to ensure better coverage of the SNPs of interest.

### dhfr
When I looked at the dhfr clusters, I blasted the top 10 or so and it turned out that a lot of them came up as AMA1 or even bacterial stuff! Super weird.

The dhfr amplicon is not longer than 600bp - it's 549 bp which means in theory it should have enough overlap to align well. However, for some reason the reverse reads are not even close to 300 bp - they are more like 180bp of nice sequence followed by random bursts. The SNP of interest falls ~20bp from the end of that 180bp nice part which means that some reads contained it and some did not. To combat this, I extracted dhfr and required a minLen of 146 (which would just barely include the SNP). I also tried the -compareSeq flag, in which you can provide a reference sequence the read must approximately match, but this produced exactly the same result. In the end I got roughly 900-1000 reads per library. I ran these through the pipeline and got a lot of PopUIDs that look like they go with each other, and all of those have the wild-type SNP (as expected). There are also a bunch that look completely different so that's odd.

I'm also going to try the SNP program on dhfr.


