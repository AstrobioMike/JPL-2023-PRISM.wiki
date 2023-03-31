---

> This page holds links to all the tools we used, as well as how they were all installed with conda. 

---

**Page Contents**
- [Tools used](#tools-used)
- [Conda installations](#conda-installations)

---

## Tools used

| Purpose | Tool used |
|----|----|
| Read-quality assessment | [fastqc]() |
| Read trimming/filtering | [fastp]() |
| Genome assembly | [spades]() |
| Assembly summary | [bit]() |
| Assembly quality assessment | [checkm2]() |
| Genome taxonomy assignment | [gtdbtk]() |
| Genome annotation | [bakta]() |

---

## Conda installations

See [here for an introduction to conda](https://astrobiomike.github.io/unix/conda-intro), once conda is installed as described on that page, the below commands were run to create all of the environments holding all the programs we used.

**mamba**

```bash
conda install -y -c conda-forge mamba
```

**fastqc and fastp**

```bash
mamba create -y -n qc -c conda-forge -c bioconda -c defaults \
             fastqc=0.11.9 multiqc=1.12 fastp=0.23.2
```

**spades and bit**
```bash
mamba create -y -n assembly -c conda-forge -c bioconda -c defaults -c astrobiomike \
             spades=3.15.5 bit=1.8.57
```

**checkm2**

```bash
mamba create -y -n checkm2 -c conda-forge -c bioconda -c defaults checkm2=1.0.1
```

**gtdbtk**
```bash
mamba create -y -n gtdbtk -c conda-forge -c bioconda -c defaults gtdbtk=2.2.6
```

**bakta**
```bash
mamba create -y -n bakta -c conda-forge -c bioconda -c defaults bakta=1.7
```

---
