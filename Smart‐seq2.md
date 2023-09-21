Adapted from [Picelli et al. 2014](https://www.nature.com/articles/nprot.2014.006) "Full-length RNA-seq from single cells using Smart-seq2"

## Preview

Total protocol takes ∼2 days from cell picking to having a final library ready for sequencing; sequencing will require an additional 1–3 days depending on the strategy and sequencer.

This protocol was developed for single cells but works equally well on purified total RNA of a few picograms or more.

**Flow-chart of protocol:**

![image](https://github.com/delCampoLab/notebook/assets/52967219/eba77929-06eb-46ed-a594-704a27ccf3f5)


**Notes:**
1) Cells should first be disaggregated into a single-cell suspension, and you should aim for rapid processing at near-physiological conditions. A lengthy procedure can lead to unwanted alterations in gene expression or, worse, to the death of a large fraction of the cell population. Therefore, cells should be picked promptly (in <30 min if possible) and immediately placed in lysis buffer containing a ribonuclease inhibitor that blocks RNA degradation and stabilizes the RNA.

2) Tubes or plates containing single cells should be kept on ice or on an IsoFreeze PCR rack during collection and stored at −80 °C if not processed immediately.

3) The RT reaction is normally performed at 42 °C for 90 min when using commercial Smart-seq. However, some RNAs form secondary structures (such as hairpins or loops) that might cause the enzyme to terminate chain elongation owing to steric hindrance. This undesired effect[15](https://www.nature.com/articles/nprot.2014.006#ref-CR15),[16](https://www.nature.com/articles/nprot.2014.006#ref-CR16),[17](https://www.nature.com/articles/nprot.2014.006#ref-CR17) can, to some extent, be overcome by the addition of trehalose and betaine (N,N,N-trimethylglycine)[18](https://www.nature.com/articles/nprot.2014.006#ref-CR18),[19](https://www.nature.com/articles/nprot.2014.006#ref-CR19).

4) The fragments in the tagmented DNA library have an average size that usually ranges from 200 to 600 bp and are ready for enrichment PCR. We followed the protocol developed by Illumina that allows the pooling of up to 96 samples through the use of a dual-index strategy, referred to as index 1 (i7) and index 2 (i5). Samples were pooled after enrichment PCR and sequenced together on the same lane of the Illumina sequencers.

## Reagents

- Dulbecco's phosphate-buffered saline (DPBS), no calcium, no magnesium (Gibco, cat. no. 14190-144)

- 1× TrypLE Express enzyme, no phenol red (Gibco, cat. no. 12604-021)

- RNaseZap (Ambion, cat. no. AM9780)

- DNA-OFF (Takara Bio, cat. no. 9036)

- Triton X-100 (Sigma-Aldrich, cat. no. T9284)

- dNTP mix (10 mM each; Fermentas, cat. no. R0192)

- First-strand buffer (5×; 250 mM Tris-HCl, pH 8.3, at room temperature (25 °C); 375 mM KCl; 15 mM MgCl2; Invitrogen, cat. no. 18064-014)

- DTT (Invitrogen, cat. no. 18064-014)

- Superscript II reverse transcriptase (Invitrogen, cat. no. 18064-014)

- Recombinant RNase inhibitor (Clontech, cat. no. 2313A)

- Betaine (BioUltra ≥99.0%; Sigma-Aldrich, cat. no. 61962)

- Magnesium chloride (MgCl2; anhydrous; Sigma-Aldrich, cat. no. M8266)

- Distilled water (Gibco, cat. no. 10977)

- KAPA HiFi HotStart ReadyMix (2×; KAPA Biosystems, cat. no. KK2601)

- Agencourt Ampure XP beads (Beckman Coulter, cat. no. A 63881)

- Ethanol 99.5% (vol/vol); Kemethyl, cat. no. SN366915-06)

- EB solution (10 mM Tris-Cl, pH 8.5; Qiagen, cat. no. 19086)

- TruSeq dual-index sequencing primer kit for single-read runs (Illumina, cat. no. FC-121-1003) or paired-end runs (Illumina, cat. no. PE-121-1003)

- Nextera XT DNA sample preparation kit, 96 samples (Illumina, cat. no. FC-131-1096)

- Nextera XT 24-index kit, 96 samples (Illumina, cat. no. FC-131-1001)

- Adapter oligos (See [Reagent Setup](https://www.nature.com/articles/nprot.2014.006#Sec8)). 

     - All oligos except the LNA-modified TSO were ordered from commercial vendor Biomers.net (http://www.biomers.net/) and were subjected to HPLC purification. LNA-modified TSO was ordered from Exiqon (http://www.exiqon.com/).

- CASAVA 1.8.2 (Illumina) software, freely available for the Linux environment



## Equipment
- Center-well organ culture dish, 60 × 15 mm polystyrene dish (Corning, cat. no. 353037)

- Microcentrifuge tubes, polyallomer (Beckman Coulter, cat. no. 357448)

- Microcentrifuge Safe-Lock tubes, polypropylene (Eppendorf, cat. no. 0030 120.086)

- Falcon polystyrene conical tube (50 ml, BD Biosciences, cat. no. 352095)

- Mini vortexer (VWR, cat. no. 82019-170)

- Thermal cycler (S1000, Bio-Rad)

- Magnetic stand 96 (Ambion, cat. no. AM10027)

- 8-strip, nuclease-free, 0.2-ml, thin-walled PCR tubes with caps (Sarstedt, cat. nos. 72.985.002 and 65.989.002)

- V-bottom plates (96 well; VWR, cat. no. 47743-996)

- Filter tips: 10, 20, 100 and 200 μl (Gilson, cat. nos. F171203, F171303, F171403 and F171503)

- Qubit assay tubes (Invitrogen, cat. no. Q32856)

- Qubit dsDNA high-sensitivity (HS) kit (Invitrogen, cat. no. Q32851)

- Qubit 2.0 fluorometer (Invitrogen, cat. no. Q32866)

- Agilent 2100 Bioanalyzer (Agilent Technologies, cat. no. G2938C)

- Agilent high-sensitivity DNA kit (Agilent Technologies, cat. no. 5067-4626)

- A compatible Illumina DNA sequencing instrument (instruments currently on the market are the MiSeq, HiSeq 2000, HiSeq 2500)

## Reagent Prep

1. Cell lysis buffer
     - Combine 0.2% (vol/vol) Triton X-100 and 2 U μl−1 RNase inhibitor. This buffer can be stored at 4 °C for 6 months.

2. TSO
      - (5′-AAGCAGTGGTATCAACGCAGAGTACATrGrG+G-3′) At the 5′ end, this TSO carries a common primer sequence, whereas, at the 3′ end, there are two riboguanosines (rG) and one LNA-modified guanosine (+G) to facilitate template switching. Dissolve TSO in TE buffer. TSO can be stored in 100 μM aliquots at −80 °C for 6 months. Avoid repeated freeze-thaw cycles.

3. Oligo-dT30VN
     - (5′–AAGCAGTGGTATCAACGCAGAGTACT30VN-3′) This anneals to all the RNAs containing a poly(A) tail. The 3′ end of this oligonucleotide contains 'VN', where 'N' is any base and 'V' is either A, C or G. The two terminal nucleotides are necessary for anchoring the oligonucleotide to the beginning of the polyA tail and to avoid unnecessary amplification of a long stretch of adenosines. Dissolve the oligonucleotide in TE buffer, to a final concentration of 100 μM. Store this oligo at −20 °C for 6 months.

4. ISPCR oligo
     - (5′-AAGCAGTGGTATCAACGCAGAGT-3′) This oligo acts as PCR primer in the amplification step after RT. Dissolve the oligonucleotide in TE buffer to a final concentration of 100 μM. This oligo can be stored at −20 °C for 6 months.


## Procedure:
### Preparing single-cell samples (~15 mins)
- Use a thermal cycler with a heated lid set to 105 °C for all incubations throughout this protocol.
1. Clean the hood with RNaseZap and DNA-OFF solutions before setting up the working plates. Spray pipettes with RNaseZap.

2. Dilute the oligo-dT30VN primer to 10 μM by adding 10 μl of 100 μM oligo-dT primers and 90 μl of nuclease-free water to a tube and mix well.

3. Prepare cell lysis buffer by adding 1 μl of RNase inhibitor to 19 μl of a 0.2% (vol/vol) Triton X-100 solution. If you are working with purified RNA, this step can be omitted and a corresponding volume of water can be used instead.

4. Isolate single cells in the lowest possible volume (preferably ≤0.5 μl, possibly 0.3 μl) or pipet the appropriate amount of RNA into a 0.2-ml thin-walled PCR tube. Single cells can be obtained either by using a micro capillary pipette or via FACS.

5. Place each single cell into a 0.2-ml thin-walled PCR tube containing 2 μl of cell lysis buffer, 1 μl of oligo-dT primer and 1 μl of dNTP mix.

6. Quickly vortex the tube to mix, and then spin down the solution (**700g for 10 s at room temperature**) and immediately _place it on ice_.

7. Incubate the samples at **72 °C for 3 min** and _immediately put the tube back on ice_.

8. Spin down the samples (**700g for 10 s at room temperature**) to collect the liquid at the bottom of the tubes, and then _put them immediately back on ice_. The oligo-dT primer is now hybridized to the poly(A) tail of all the mRNA molecules.

### Reverse Transcription (~3 hours)
- Thaw all the reagents in advance and assemble the RT mix while performing denaturation (Step 7) to minimize bias.
9. Prepare the RT mix for all reactions plus one additional reaction by combining and mixing the reagents listed in the table below.


Component | Volume (μl) | Final concentration
-- | -- | --
SuperScript II reverse transcriptase (200 U μl−1) | 0.50 | 100 U
RNAse inhibitor (40 U μl−1) | 0.25 | 10 U
Superscript II first-strand buffer (5×) | 2.00 | 1×
DTT (100 mM) | 0.50 | 5 mM
Betaine (5 M) | 2.00 | 1 M
MgCl2 (1 M) | 0.06 | 6 mM
TSO (100 μM) | 0.10 | 1 μM
Nuclease-free water | 0.29 | –
Total volume | 5.70 | –

10. Add 5.7 μl of the RT mix to the samples from Step 9 to obtain a final reaction volume of 10 μl. Mix the reaction by gently pipetting up and down a few times without forming bubbles.

11. Spin down the samples (700g for 10 s at room temperature) to collect the liquid at the bottom of the tubes, and incubate the reaction in a thermal cycler with a heated lid, as detailed below. Note that the ten cycles after the initial incubation at 42 °C for 90 min are not crucial for a successful reaction, but they give a marginal increment in yield.


Cycle | Temperature (°C) | Time | Purpose
-- | -- | -- | --
1 | 42 | 90 min | RT and template-switching
2–11 | 50 | 2 min | Unfolding of RNA secondary structures
  | 42 | 2 min | Completion/continuation of RT and template-switching
12 | 70 | 15 min | Enzyme inactivation
13 | 4 | Hold | Safe storage

</div></div></div></li></ol><br class="Apple-interchange-newline">

### PCR pre-amplification (~3 hours)
- The number of PCR cycles depends on the input amount of RNA. We typically use 18 cycles for single eukaryotic cells to obtain ∼1–30 ng of amplified cDNA. The number of cycles can be increased for smaller cells (with less RNA content) or lowered for large cells (with more RNA).
12. Prepare the PCR mix for all reactions plus one additional reaction by combining and mixing the following components:



Component | Volume (μl) | Final concentration
-- | -- | --
First-strand reaction | 10 | –
KAPA HiFi HotStart ReadyMix (2×) | 12.50 | 1×
IS PCR primers (10 μM) | 0.25 | 0.1 μM
Nuclease-free water | 2.25 | –
Total volume | 25 | –


13. Add 15 μl of PCR mix to each tube from Step 12, which contains the first-strand reaction. Vortex the tubes to mix, and then spin them down (700g for 10 s at room temperature) to collect the liquid at the bottom of the tubes.

14. Perform the PCR in a thermal cycler by using the following program:



Cycle | Denature | Anneal | Extend | Hold
-- | -- | -- | -- | --
1 | 98 °C, 3 min | – | – | –
2–19 | 98 °C, 20 s | 67 °C, 15 s | 72 °C, 6 min | –
20 | – | – | 72 °C, 5 min | –
21 | – | – | – | 4 °C

_**PAUSE POINT: PCR product can be stored at −20 or −80 °C for 6 months or longer.**_



### PCR Purification (~45 mins)
- It is important that the ethanol solution is freshly prepared every time, as ethanol absorbs moisture from the environment, thus changing the final concentration.

15. Before commencing the purification steps, equilibrate Ampure XP beads at room temperature for 15 min, and then vortex well for several seconds.

16. Add 25 μl of Ampure XP beads (1:1 ratio) to each sample from Step 14 and mix by pipetting up and down ten times or until the solution appears homogeneous. Transfer solutions to a 96-well plate with compatible magnet stand.

17. Incubate the mixture for 8 min at room temperature to let the DNA bind to the beads.

18. Place the 96-well plate on the magnetic stand for 5 min or until the solution is clear and the beads have been collected at one corner of the well.

19. While samples are on the magnet, carefully remove the liquid without disturbing the beads.

20. Wash the beads with 200 μl of 80% (vol/vol) ethanol solution. Incubate the samples for 30 s and then remove the ethanol.

21. Repeat Step 20 once more.

22. Remove any trace of ethanol and let the beads dry completely, leaving the plate at room temperature for 5 min or until a small crack appears on the surface of the beads.

**Avoid overdrying the beads because this will make their resuspension in the designated buffer more difficult. As a precaution, cover the plate during this step or protect it from any possible source of contamination or air flows that might disperse the beads around the well, thus leading to cross-contamination between adjacent wells (especially, when the beads are overdried).**

23. Add 17.5 μl of EB solution (or nuclease-free water). Mix ten times to re-suspend the beads.

24. Incubate the plate off the magnet for 2 min.

25. Place the plate on the magnetic stand and leave it for 2 min or until the solution appears clear and beads have accumulated in a corner of the well.

26. Set the volume of the pipette to 15 μl, collect the supernatant without disturbing the beads and transfer it to a fresh 0.2-ml thin-walled PCR tube.

### QC cDNA (~1 hour)

27. Check the size distribution on an Agilent high-sensitivity DNA chip. A good library should be free of short (<500 bp) fragments and should show a peak at ∼1.5–2 kb.

### Tagmentation Reaction
- When you are using the Nextera XT DNA sample preparation kit, the input should never exceed 1 ng. An excess of DNA leads to incomplete cutting and libraries with longer average size.

28. Tagmentation is carried out by using the Illumina Nextera XT DNA sample preparation kit. Set up the tagmentation reaction on ice as follows and mix the solution carefully with a pipette:


Component | Volume (μl) | Final concentration
-- | -- | --
Tagment DNA buffer (TD, 2×) | 10 | 1×
Amplicon tagment mix | 5 | –
DNA from PCR | Variable | –
Nuclease-free water | Variable | –
Total volume | 20 | –

**We recommend assembling the reaction on ice. The Tn5 enzyme has optimal activity at 55 °C, but some activity also occurs at room temperature.**

29. Perform the tagmentation reaction in a thermal cycler by using the following program:



Cycle | Temperature (°C) | Time
-- | -- | --
1 | 55 | 5 min
2 | 4 | Hold



### Stripping Tn5 transposase off the tagmented DNA (~5 mins)

30. To strip off the Tn5, add 5 μl of NT buffer (Nextera XT DNA sample preparation kit) to the 20-μl solution containing the tagmented DNA (from Step 29). Pipet the solution up and down a few times to mix.

31. Incubate the mixture for 5 min at RT. DNA is now ready for the final enrichment PCR.

### Amplification of adapter-ligated fragments (~1 hour)

32. Prepare the enrichment PCR in a 0.2-ml tube using the reagents from the Nextera XT kit.


Component | Volume (μl) | Final concentration
-- | -- | --
DNA | 25 | –
Nextera PCR master mix | 15 | –
Index 1 primers (N7xx) | 5 | –
Index 2 primers (N5xx) | 5 | –
Total volume | 50 | –

33. Next, perform the PCR by using the following program:



Cycle | Denature | Anneal | Extend | Hold
-- | -- | -- | -- | --
1 | – | – | 72 °C, 3 min | –
2 | 95 °C, 30 s | – | – | –
3–14 | 95 °C, 10 s | 55 °C, 30 s | 72 °C, 30 s | –
15 | – | – | 72 °C, 5 min | –
16 | – | – | – | 4 °C


- The number of cycles depends on the amount of DNA used for tagmentation. If we are starting from 100 pg of amplified cDNA, we usually perform 12 PCR cycles. The optimal number of cycles depends on the sample and the experiment. It may be helpful to run a range of cycles to determine the best conditions. Above are cycling guidelines on the basis of the input DNA used for tagmentation.

500–1,000 | 6–8
-- | --
100–500 | 10–12
50–100 | 12–14
10–50 | 14–16


### PCR Purification (~45 mins)

34. Repeat Steps 15–24, but use only 30 μl of AMPure XP beads in a ratio of 0.6:1. This will minimize the carryover of primer dimers.

35. Place the tube on the magnetic stand to capture the beads for 2 min or until the solution is clear. Set the volume of the pipette to 15 μl, collect the supernatant and transfer it into a new 1.5-ml polyallomer tube to minimize DNA absorption to the tube during long-term storage.

### QC final cDNA (~1 hour)

36. Measure the concentration of each library by Qubit according to the manufacturer's instructions. Check the size distribution on an Agilent high-sensitivity chip. Size distribution varies according to the amount of DNA used in the tagmentation. As a rule of thumb, a broad peak with an average size of 300–800 bp will be observed.

**PAUSE POINT: The sample can be stored after this step at −20 °C for 3 months.**

### Library Pooling

37. Perform a dilution of the library, aiming to get a 2 nM solution. Use the concentration (ng μl−1) obtained with the Qubit and the average size obtained on the Bioanalyzer to calculate the molarity of the final library.

38. Measure the diluted library by Qubit and adjust the concentration to get 2 nM, if necessary.

39. Pool equal nanomoles of each sample, ensuring that none of them has the same combination of N5xx and N7xx adapters. If you are pooling just a few samples (especially fewer than six), make sure that you maintain the color balance for each base of the index read, or else the index read sequencing might fail because of registration failure. Check the Nextera DNA sample preparation guide (available at http://www.illumina.com/) to determine the compatibility of each index.

40. Measure once again the concentration of the pooled libraries by Qubit, and then adjust the concentration to 2 nM, if necessary.


### DNA Sequencing (1-2 days)

41. Perform single-end or paired-end sequencing of the libraries according to the manufacturer's protocol and by using the TruSeq dual-index sequencing primers on either a HiSeq 2000, 2500 or MiSeq instrument; a 50-bp single-end sequencing on a HiSeq 2000 takes ∼2 d, whereas that on a MiSeq takes less than 1 d. The degree of multiplexing per lane depends on the read depth obtained on each instrument. Multiplex sequencing of 50 libraries on a single HiSeq 2000, from which 200 million reads are regularly obtained, would give an average sequence depth of 4 million reads per cell. If the experiment is designed to identify SNPs, mutations or RNA splice variants, one might require a higher sequence depth per cell by pooling fewer libraries per lane.

### Data Analysis (~1 day)

42. Export raw sequences and quality scores in FastQ format for all clusters that passed filtering (i.e., pass filter clusters) using CASAVA software.

43. Use the index reads to demultiplex the sequenced reads into correct sample origin (i.e., cells).

44. Align the reads to the genome and transcriptome by using an aligner developed for RNA-seq data.

45. Estimate gene expression levels for each gene or transcripts by following dedicated protocols, e.g., ref. [36](https://www.nature.com/articles/nprot.2014.006#ref-CR36).











