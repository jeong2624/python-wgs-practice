<p align="center">
  <img src="assets/banner.svg" alt="python-wgs-practice: germline and somatic calling in Python" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-2.7-3776AB?logo=python&logoColor=white" alt="Python 2.7">
  <img src="https://img.shields.io/badge/GATK-4.1.8.1-1F6FEB" alt="GATK 4.1.8.1">
  <img src="https://img.shields.io/badge/data-WGS%20%7C%20WES-6E56CF" alt="WGS or WES">
</p>

## 📖 About

A personal learning project: WGS (Whole Genome Sequencing) and WES (Whole Exome Sequencing) analysis scripts written with Python classes and the `subprocess` module, from FASTQ files to variant calling and annotation.

> 🔄 **Next version:** I rebuilt the germline workflow in Nextflow: [nextflow-wgs-practice](https://github.com/jeong2624/nextflow-wgs-practice)

## 🧬 Workflow

```mermaid
flowchart TD
    A([FASTQ]) --> B[FastQC] --> C[BWA-MEM2] --> D[SAMtools<br/>fixmate, sort, markdup] --> E[GATK BQSR]
    E --> G[Germline<br/>HaplotypeCaller, GenotypeGVCFs]
    T([Tumor and normal BAM]) --> S[Somatic<br/>Mutect2, FilterMutectCalls]
    G --> N[ANNOVAR]
    S --> N
```

## 🚀 Usage

The scripts run on Python 2.7. Pass the data directory **with a trailing slash**.

```bash
python2 Basic_step.py /path/to/data/          # QC, alignment, BQSR
python2 Germline.py /path/to/data/            # germline calling and annotation
python2 Somatic.py /path/to/data/             # somatic calling and annotation
python2 Supplementary_step.py /path/to/data/  # trimming or SAMtools steps
```

FastQC, SAMtools and sickle must be on your `PATH`. Other tool locations can be set with environment variables.

| Variable | Default |
|---|---|
| `BWA_MEM2` | `bwa-mem2` |
| `GATK` | `gatk` |
| `ANNOVAR_DIR` | current directory |

The reference genome, its indexes, known sites and the ANNOVAR database (`pipeline/humandb/`) need to be prepared beforehand.

## 📁 Project structure

```text
├── Basic_step.py          # FASTQ to recalibrated BAM
├── Germline.py            # germline workflow
├── Somatic.py             # somatic workflow
├── Supplementary_step.py  # optional steps
└── pipeline/              # one class per analysis step
```

## 📚 References

- [[생물정보학 강의] DNA 분석 파이프라인 만들기](https://youtu.be/6GJ3GqkUK94)
- "Introduction to Next Generation Sequencing technologies I" (lecturer: Han, Mi-Ryung), Life Sciences, Incheon National University, Korea (2020)
