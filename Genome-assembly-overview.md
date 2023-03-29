This page provides a high-level overview of what we're going to do to assemble our genomes on Day 2.

This figure depicts a simplified overview of bacterial genome sequencing and assembly:

<a href="https://github.com/AstrobioMike/JPL-2023-PRISM/blob/main/images/genome-assembly-overview.png"><img width="95%" src="https://github.com/AstrobioMike/JPL-2023-PRISM/blob/main/images/genome-assembly-overview.png"></a>  

You folks already performed the extract DNA step, and the sequencing facility sequenced the DNA for us and sent us "reads" (the short fragments of DNA that were sequenced).

The below is a high-level view of the process we're going to take to go from these reads to having an assembled genome.

---

## Read quality assessment and filtering

Sequencers attempt to read the "sequence" of DNA letters (A,T,C, and G). They assign a sort of confidence score to each letter they read, called a [Phred quality score](https://en.wikipedia.org/wiki/Phred_quality_score). These typically range from 0-40, with higher values meaning greater confidence in the letter. This is a logarithmic scale, such that, if a base has an associated quality score of 20, there is a 1 in 100 chance that it is incorrect. If it has a score of 30, there is a 1 in 1,000 chance it is incorrect. Here is a summary table from the [wiki](https://en.wikipedia.org/wiki/Phred_quality_score):

<p align="center">
<img src="https://user-images.githubusercontent.com/13923308/228588357-db7ef7f2-975f-4d6b-b919-fe23dafaf1f3.png" width="40%">
</p>
<br>
<br>

### Fastq format
The data we get back from the sequencer, what we'd call our "raw reads", is in what's known as [fastq format](https://en.wikipedia.org/wiki/FASTQ_format). This has the sequence information and the quality information packaged together. Each "read" is comprised of four lines in this defined format, so one read would look like this:

```
@read_1
ATCGGACTT...
+
5D2#MIIIG...
```