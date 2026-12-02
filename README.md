# Genome annotation and functional assignment

*HSE University bioinformatics coursework (2023).*

This repository contains outputs from a bacterial genome-annotation assignment: predicted genes, protein sequences, and sequence similarity results used for functional annotation. The original analysis was performed in two Google Colab notebooks, linked below; **their executable source is not stored in this repository**.

## Coursework outputs

The original report records:

| Measure | Count |
| --- | ---: |
| Predicted genes | 3,613 |
| Genes annotated using comparison with bacterium MIL-1 | 3,331 |
| Swiss-Prot annotation matches reported | 54 |
| Genes without a functional annotation | 282 |

These values are copied from the original coursework README, not recalculated here. The categories are not asserted to be mutually exclusive.

## Repository contents

- [`data/GENOME.gbk`](data/GENOME.gbk) — GenBank-format genome annotation output.
- [`data/gms2.lst`](data/gms2.lst) — gene prediction listing.
- [`data/proteins.fasta`](data/proteins.fasta) — predicted protein sequences.
- [`data/scaffolds.hits_from_MIL_1.txt`](data/scaffolds.hits_from_MIL_1.txt) — comparison results against MIL-1.
- [`data/scaffolds.hits_from_SwissProt.txt`](data/scaffolds.hits_from_SwissProt.txt) — Swiss-Prot similarity results.

## Original notebooks

- [Google Colab notebook 1](https://colab.research.google.com/drive/1xxHd2YpKdpN2_1--WAeSJO_asl-qR2Q_)
- [Google Colab notebook 2](https://colab.research.google.com/drive/11J7W1TCt3SX8VoydA8TShHdKt39EgC36)

The workflows require the original input assembly, reference databases, and software configurations. Their availability and versioning have not been verified, so **this repository should be regarded as coursework outputs and documentation, not a fully reproducible workflow**.

## Original notes (Russian)

# hse23_hw2  
**Ссылки на гугл-коллаб ноутбуки:**  
https://colab.research.google.com/drive/1xxHd2YpKdpN2_1--WAeSJO_asl-qR2Q_?authuser=0#scrollTo=31X2AhJx-EdV  
https://colab.research.google.com/drive/11J7W1TCt3SX8VoydA8TShHdKt39EgC36?authuser=0#scrollTo=oBMcRgyHGzdb  
**1. Число предсказанных генов:** 3613     
**2. Число аннотированных через сравнение с бактерией MIL-1:** 3331    
**3. Используя БД SwissProt:** 54    
**4. Без аннотации функции:** 282 
