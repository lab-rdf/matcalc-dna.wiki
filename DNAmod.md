DNAmod is a tool for retrieving DNA sequences for genomic coordinates.

# Command line

## Encoding a genome
DNAmod uses genomes encoded in a 2bit/1bit format. You can download pre-encoded, ready to use use, genomes from this site for **hg19/grch37**, **grch38**, and **mm10/grcm38**. To encode your own genome, you can DNAmod in the command line mode with the following options:

```
java -Xmx1G -jar edu.columbia.rdf.matcalc.toolbox.dna.app.jar \
encode \
--genome=hg19 \
--genome-dir=/path/to/fasta/files/
```
1. **`encode`** tells the application to run the encoding tool.
2. **`--genome`** specifies the name of the genome.
3. **`--genome-dir`** specifies a directory that must contain gzipped fasta files (e.g. **`chr1.fa.gz`**), such as those obtainable from the **UCSC** where each file contains one chromosome. The chromosomes will be named by their fasta heading.
4. Once run, **`<genome>.zip`** will be created containing all of the chromosomes found in the **`genome-dir`**.

