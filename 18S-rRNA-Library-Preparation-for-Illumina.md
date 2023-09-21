18S rRNA Library Preparation for Illumina

The 18S protocol detailed here is designed to amplify eukaryotes broadly with a focus on microbial eukaryotic lineages. The primers are based on those of Bass and del Campo, 2020 (EJP), though modified using a shorter length forward (616F) and designed to be used with the Illumina platform. In order to run 18S libraries on the MISeq and HiSeq please make sure you read the supplementary methods of Caporaso et al. 2012 ISME J very carefully – the sequencing center *may* need to make your sample more complex by adding 5-10% PhiX to your run. 

Bass D & del Campo J. 2020. Micro-eukaryotes in animal and plant microbiomes: Ecologies of disease? European Journal of Protistology. DOI:10.1016/j.ejop.2020.125719

Caporaso JG, Lauber CL, Walters WA, Berg-Lyons D, Huntley J, Fierer N, Owens SM, Betley J, Fraser L, Bauer M, Gormley N, Gilbert JA, Smith G, Knight R. 2012. Ultra-high-throughput microbial community analysis on the Illumina HiSeq and MiSeq platforms. ISME J.
Stoeck T, Bass D, Nebel M, et al. (2010) Multiple marker parallel tag environmental DNA sequencing reveals a highly complex eukaryotic community in marine anoxic water. Molecular Ecology 19, 21-31.

## Inventory/Ordering Mats/Reagents

Make sure you have enough of everything in stock and ensure you order all the primers you require. Estimated mats/reagents are listed below if using **Option 1** from below. NOTE: P10 XL are used **IF** the DNA is in deep-well plates. *This is only a guideline*

| Item                    | Est. Per n=96 |
|-------------------------|---------------|
| Tips (Boxes)            |               |
| P10                     | 3             |
| P10 XL                  | 1             |
| P20/200                 | 8             |
| P1000                   | 0.5           |
| 96 Well Plates          | 6             |
| 96 Well Plate Sealers   | 6             |
| Gloves (Box 250)        | 1             |
| Reagent Resevoirs       | 3             |
| Qubit Tubes             | 98            |
|                         |               |
| Reagents                |               |
| Mastermix (µL)          | 530           |
| Molecular H2O (mL)      | 8.50          |
| AMPure Beads (µL)       | 4735          |
| Sybr Safe (µL)          | 4             |
| Agarose (g)             | 4             |
| 1x TAE (mL)             | 400           |
| 100bp Ladder (µL)       | 30            |
| EtOH 80% (mL)           | 18.70         |
| Qubit Working Sol. (mL) | 19.50         |

Order your primers first and foremost. Beyond your forward and barcoded reverse, you will need sequencing primers (Read 1, Read 2, and Illumina Adapter) listed below to send along with your barcoded pcr products. 

## Amplification primers

The primer sequences in this protocol are always listed in the 5’ -> 3’ orientation. This is the orientation that should be used for ordering. See primer tips and getting started for information on ordering, concentration, and resuspension.  

Primer constructs designed by David Bass and Javier del Campo: 

EMP18S_616F_dC  PCR Primer Sequence – Forward primer
----------------------------------------------------------------------------------------------------------------------------

Field number (space-delimited), description: 

1. 5' Illumina adapter
2. Forward primer pad
3. Forward primer linker
4. Forward primer (616F)

```AATGATACGGCGACCACCGAGATCTACAC TATCGCCGTT CG TTAAARVGYTCGTAGTYG```

~ 53bp ordered from IDT ($18.00) lab ready IDTE Buffer 8.0 100µM (**Needs to be diluted 1:10**)

EMP18S_UNonMetDB  PCR primer sequence – Reverse primer, barcoded
Each sequence contains different barcode
----------------------------------------------------------------------------------------------------------------------------

1. Reverse complement of 3' Illumina adapter
2. Golay barcode
3. Reverse primer pad
4. Reverse primer linker
5. Reverse primer (UNonMetDB)

```CAAGCAGAAGACGGCATACGAGAT XXXXXXXXXXXX AGTCAGTCAG CA CTTTAARTTTCASYCTTGCG```

~ 69bp ordered from IDT in 96 well plates (~$2000/plate) lab ready IDTE Buffer 8.0 100µM (**Needs to be diluted 1:10**)
  
## PCR Conditions for EMP18S_616F/EMP18S_UNonMetDB:

Complete reagent recipe (master mix) for 1X PCR reaction: Add orders 1-3 together and distribute to PCR tubes first, add reverse then DNA after.

| Order |   Component           | Volume/Rxn | *rxn# x 10%                   |
|-------|:---------------------:|------------|-------------------------------|
| 1     | PCR Grade H2O         |  13.0 µL   | (13.0 * run#) * 1.1 = volume  |
| 2     | PCR Master Mix        |  10.0 µL   |  (10.0 * run#) * 1.1 = volume |
| 3     | Forward primer (10µM) |   0.5 µL   | (0.5 * run#) * 1.1 = volume   |
| 4     | Reverse primer (10µM) |   0.5 µL   |                               |
| 5     | Template DNA          |   1.0 µL   |                               |
|       | Total Volume          |   25.0 µL  |                               |

Notes:

PCR grade water was purchased from MoBio Laboratories (MoBio Labs: Item #17000-11)
Platinum Hot Start 2X PCR Master Mix (Invitrogen: Catalog# 13000013)
Final primer concentration of mastermix: 0.2 µM 

Thermocycler Conditions Note: Thermocycler conditions optimized for 96 well cyclers. 
### PCR Profile
| Temp  | Duration | Cycles |
|-------|----------|--------|
| 94 °C | 3 min    |        |
| 94 °C | 45 s     |  X 35  |
| 57 °C | 60 s     |  X 35  |
| 72 °C | 90 s     |  X 35  |
| 72 °C | 10 min   |        |
| 4 °C  | Hold     |        |

*Total Duration is 2hrs and 43min (Note: EMP_18S protocol programmed in lab thermocyclers)*

## Protocol:

**Optional** - Amplify samples in duplicate, meaning each sample will be amplified with 2 replicate 25 µL PCR reactions.  These are generally done in 2 separate replicate plates (for 96 well thermocyclers).

Combine duplicate PCR reactions into one plate so that all 2 replicate reactions of the same sample are pooled together. Combination will result in a total of 50 µL of amplicon for each reaction. Do NOT combine reactions of different samples at this point.

Run amplicons (with duplicates pooled) on an agarose gel. 

### Gel Prep: Depending on amount needed, follow this ratio
| Component  | Quantity |
|------------|----------|
| Agarose    | 2.0 g    |
| TAE 1x     | 200 mL   |
| Microwave  | 2 min    |
| Sybr Safe  | 2.0 µL   |

Swirl until clear, wait approx 2-4 min to cool before placing into mould, hot liquids will warp combs. Make sure to fully let cool, this will prevent smearing on gel imaging. **Run @80 V for 60 min**. 

#### Expected band size for EMP18S_616F/EMP18S_UNonMetDB is roughly 530 bp. Dimers will appear around 100 bp

## **NOTE**: The following order will depend on several factors, proceed with guidance.

### **Option 1: Samples cleaned in 96-well plate, then diluted and pooled**

Bead clean-up PCR products using the uploaded [clean-up protocol](https://github.com/delCampoLab/notebook/blob/master/PCR%20Product%20AMPure%20Bead%20Clean.pdf) using a 1:1 AMPure bead to DNA input ratio.

Quantify amplicons with Qubit in **ng/µL** (see manufacturers protocol; Catalog no. Q32866) 

Dilute all samples to 4nM according to the [dilutions calculator](https://github.com/delCampoLab/notebook/blob/master/LibPrep_Dilutions_Calculator.xlsx) and pool 5 µL of each sample together in a 1.5 mL eppie. 


### **Option 2: Diluting samples first, then pool and clean**

Quantify amplicons with Qubit in **ng/µL** (see manufacturers protocol; Catalog no. Q32866) 

Combine equimolar amounts of amplicons into a single, sterile tube.  Generally 240 nmoles of DNA per sample are pooled.  However, higher amounts can be used if the final pool will be gel isolated or when working with low biomass samples. 

Clean Amplicon pool using QIAquick PCR Purification Kit # 28104 according to the manufacturer’s instructions. If working with more than 96 samples, the pool may need to be split evenly for cleaning and then recombined. 

Optional: if spurious bands were present on gel (in step 3), ½ of the final pool can be run on a gel and then gel extracted to select only the target bands. 

Measure concentration and 260/280 of final pool that has been cleaned. For best results the 260/280 should be between 1.8-2.0. 

Evaluate the quality with the Bioanalyzer and send the trace data to the sequencing center. Alternatively, it can be done by the the sequencing center (UCLA charges 120$)

## Option 1 and 2 continue here...

Prepare 40 µL well mixed aliquot in a separate eppie to send for sequencing (volume may vary between facilities). 

Prepare 3 additional primers at 100 µM to send along with the pooled library:

### Read 1 Sequencing Primer
----------------------------------------------------------------------------------------------------------------------------

1. Forward primer pad
2. Forward primer linker
3. Forward primer (616F)

```TATCGCCGTT CG TTAAARVGYTCGTAGTYG```

### Read 2 Sequencing Primer
----------------------------------------------------------------------------------------------------------------------------

1. Reverse primer pad
2. Reverse primer linker
3. Reverse primer (UNonMetDB)

```AGTCAGTCAG CA CTTTAARTTTCASYCTTGCG```

5' Illumina Adapter 
----------------------------------------------------------------------------------------------------------------------------

```AATGATACGGCGACCACCGAGATCTACAC```

## Important Notes
Primer ordering and resuspension: tips and getting started
Resuspension of primers is a critical step and must be done with Ultra pure water under sterile conditions. It is recommended that resuspension be done in a hood.
Stock plates are generally 100 µM and are aliquoted and diluted to 10 µM for use. 
When making stock plates it is a good idea to make multiple replicate plates so that there are back up plates of primers. 
The primer sequences in this protocol are always listed in the 5’ -> 3’ orientation. This is the orientation that should be used for ordering.  
We use the standard desalting cleanup option. 
The mammal blocking primer for 18S amplification is formatted for ordering through IDT DNA only.  
If you are using a robot the volume in the plates should be 30 µL per well or greater.  15µL per well is the absolute minimum.  

Ordering barcoded primers

Contact IDT or your primer provider to get a quote prior to ordering.  
Barcoded primers are ordered in 96 well plates at the 100 nmole scale. 
Make sure to select the option of receive the same amount per well of each primer (do not get full yield). This is generally the 8 nmole/well option. 
Select the rows option for load scheme: [Rows [A01,A02,A03]]
If you will be archiving plates of primers for later use consider selecting the option for replicate plates. 

