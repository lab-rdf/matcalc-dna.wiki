DNAmod is a tool for retrieving DNA sequences for genomic coordinates.

# Command line

## Encoding a genome
DNAmod uses genomes encoded in a 2bit/1bit format. You can download pre-encoded, ready to use use, genomes from this site for **hg19/grch37**, **grch38**, and **mm10/grcm38**. To encode your own genome, you can DNAmod in the command line mode with the following options:

```
java -Xmx1G -jar edu.columbia.rdf.matcalc.toolbox.dna.app.jar \
encode \
--genome=hg19 \
--genome-dir=/ifs/scratch/cancer/Lab_RDF/abh2138/references/ucsc/assembly/hg19/test/
```
