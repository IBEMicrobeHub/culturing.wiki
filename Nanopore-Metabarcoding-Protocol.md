## Introduction
- Essentially you are amplifying the gene of interest (Long PCR) to generate a large initial pool of genetic material, amplifying the sample again with the same primers but with UMIs (Short PCR), then only amplifying the tagged genes for the third PCR (Long PCR).
- Clean-up steps are essential between each PCR.
- Based on [Karst et al. 2019 UMI protocol](https://www.protocols.io/private/F5C5FE21305911EAAC0B0242AC110003?step=19)
- EUK rRNAO Antimetazoans Primers (will need to add UMI synthetic primer sites)
     - **SSU-F**: *UMI*- UAAYCYCAARMYAAGGCC- ***rRNAO-AntiMeta-F (18 bp)***
     - **LSU-R**: *UMI*- GUCYACCYCUCAAAB- ***rRNAO-AntiMeta-R (Anti_meta-LSU_6)***
- Primers Targeting UMI synthetic primer site
     - UMI-specific primer for SSU-F (UMI_F)
     - UMI-specific primer for LSU-R (UMI_R)

## 1. First PCR (Amplify target region)

### A. Prepare PCR Plate with the following RXN

| **Reagent**  | **Volume (µL)** |
|---|---|
| Nuclease free water  | 25.5  |
| SuperFi™ Buffer (5X) | 10  |
| dNTP mix (10 mM)  | 1 |
| Forward primer (SSU-F) (10 µM)  |  2.5 |
| Reverse primer (LSU-R) (10 µM)  |  2.5 |
| Platinum™ SuperFi™ DNA Polymerase (2 U/µL)  | 0.5  |
| DNA Template  | 5  |
| **Total**  |  **50** |


### B. Run the following program

| Steps | Temperature °C | Time |
|---|---|---|
| Initial denaturation|	95 °C |	3 min |
| *25 PCR cycles*| 	
| - Denaturation | 95 °C |	30 sec |
| - Annealing |	55 °C |	30 sec |
| - Extension |	72 °C |	6 min |
| Storage |	8 °C |	∞ |

## 2. Second PCR (Tag genes with UMIs)

### A. Dilute the DNA sample to 1 ng/µL with nuclease free water in a minimum volume of 5 µL.

### B. Prepare PCR Plate with the following RXN

| **Reagent**  | **Volume (µL)** |
|---|---|
| Nuclease free water  | 25.5  |
| SuperFi™ Buffer (5X) | 10  |
| dNTP mix (10 mM)  | 1 |
| Forward primer (SSU-F w/ UMI) (10 µM)  |  2.5 |
| Reverse primer (LSU-R w/ UMI) (10 µM)  |  2.5 |
| Platinum™ SuperFi™ DNA Polymerase (2 U/µL)  | 0.5  |
| DNA Template  | 5  |
| **Total**  |  **50** |


### C. Run the following program

| Steps | Temperature °C | Time |
|---|---|---|
| Initial denaturation|	95 °C |	3 min |
| *2 PCR cycles*| 	
| - Denaturation | 95 °C |	30 sec |
| - Annealing |	55 °C |	30 sec |
| - Extension |	72 °C |	6 min |
| Storage |	8 °C |	∞ |

### D. Clean-up PCR Product using Ampure XP Beads
- Fix ratio for longer amplicons

## 3. Third PCR (Amplification of UMI tagged sequences)
- This is when you barcode the samples for pooling (See step 19 of UMI protocol in link at top of page).

### A. Prepare PCR Plate with the following RXN

| **Reagent**  | **Volume (µL)** |
|---|---|
|Nuclease free water |	47 µL |
|SuperFi™ Buffer (5X) |	20 µL |
|dNTP mix (10 mM) |	2 µL |
|UMI_F (10 µM) |	5 µL |
|UMI_R (10 µM) |	5 µL |
|Platnium™ SuperFi™ DNA Polymerase (2 U/µL) |	1 µL |
|DNA Sample (the cleaned up PCR product) |	20 µL |
| **Total volume** |	**100 µL** |

### B. Run the following program

| Steps | Temperature °C | Time |
|---|---|---|
| Initial denaturation|	95 °C |	3 min |
| *25 PCR cycles*| 	
| - Denaturation | 95 °C |	30 sec |
| - Annealing |	60 °C |	30 sec |
| - Extension |	72 °C |	6 min |
| Final Extension |	72 °C |	5 min |
| Storage |	8 °C |	∞ |


