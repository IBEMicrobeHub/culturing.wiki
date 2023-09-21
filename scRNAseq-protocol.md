# single-cell RNA sequencing

**Goal:** Dissociate and fix coral cells for scRNA-seq.
**Notes:** Pre-Set the centrifuges at 4ºC.

## Materials & Machines
* Sample
* Gloves
* Petri dish
* Scalpel and tweezers
* Falcon tubes
* 50 mL plastic tubes
* C-tubes
* GentleMACS machine
* Rocker table (Iñaki's lab)
* Lo-bind Eppendorf tubes
* Pipettes: 100 - 1000 µL, 20-200 µL, 2 - 20 µL, 0.5 - 10 µL. & Tips!
* Freezer -20ºC & -80ºC
* Centrifuge(s)
* 70 µm MACS SMART-FILTER
* Ice
* Ice bucket
* Hemocytometer and cover glass
* Trypan Blue
* Compound microscope
* RNAse Inhibitor
* 5 mM DRAQ5
* DMSO
* Book FACS facility in CRG

## 0) Prepare Reagents
**CFASW (Ca-Free ASW with 5mM EDTA):**
| | Big bottle (1L) | Medium bottle (500 mL) |
| --- | --- | --- |
| distilled water (dH2O) | 1L | 500 mL |
| NaCl | 28,32 g | 14,16 g |
| KCl | 0,77 g | 0,385 g |
| MgCl2 | 2,56 g | 1,28 g |
| MgSO4 | 3,6 g | 1,8 g |
| NaHCO3 | 0,2 g | 0,1 g |
| EDTA | 1,86 g | 0,93 g |

**1x PBS - 0.5% BSA:**
| | Plastic tube (50mL) |
| --- | --- |
| PBS (1X) | 50 mL |
| BSA | 0,25 g |

**Fresh ACME Solution** (13:3:3:2 ratio). Prep about 21 mL per sample.
| | Plastic tube (50mL) |
| --- | --- |
| DNase/RNase-free distilled water (dH2O) | 13 mL |
| methanol | 3 mL |
| glacial acetic acid | 3 mL |
| glycerol | 2 mL |

## 1) Dissociation (1h 30 min)
1. Gently wash (twirl in 15/50 mL Falcon tube several times) the coral fragment/core in 10 mL CFASW w/ 5mM EDTA for 2:30 min.
2. Place the coral fragment into a 50 mL Falcon tube and add enough ACME solution to cover the entire fragment. Incubate at Room temperature for 3 min.
3. After incubation, use a scalpel to peel the coral tissue from the skeleton. Place the peeled tissue into a gentleMACS C-tube, then add up to 10 mL ACME.
4. Run probram "B" on the gentleMACS.
5. Incubate the C-tube on a rocker for 10 min. After incubation, place the tube onto the gentleMACS and run program "Multi_A1". Repeat this step (rocker + gentleMACs) 3 times.
6. Take 2 mL aliquot of dissociated cells and split between two samples: DNA & RNALater.
* a. For DNA sample, spin down at 7000 x g, 4°C, 7 min, remove supernatant, then store pellet at -80ºC.
* b. For RNALater sample, spin down at 7000 x g, 4°C, 7 min, then resuspend pellet in 1 mL RNALater. Store at -20ºC until ready for Probe-seq.
7. After the dissociation cycle, filter the rest of the sample through a 70 µm MACS SMART-FILTER. Re-add the filtered cell dissociates to the C-tube and run program "Multi_A1" once more. Keep sample on ice moving forward.
* a. Now would be a good time to check the quality of your cells on the hemocytometer. Just add ~8µL of dissociates (cells) to the hemocytometer, then gently place the cover glass on top and view cells with a simple compound microscope. You can mix the cells with 1µL of 1:10 diluted Trypan Blue to view viability.
Note: Only cells with intact membranes can effectively exclude the dye, so dead cells with compromised membranes become stained.
8. Centrifuge 350 x g, 4ºC, 7 min to remove from ACME solution, then re-suspend in 997 µL or 4 mL 1x PBS - 0.5% BSA before transferring to a Lo-bind Eppendorf tube.
9. Add 3 µL RNAse Inhibitor to re-suspend cells.

## 2) Staining
10. Stain the sample by adding 1 µL 5mM DRAQ5. Prepare a negative control as well for the sequencing center (another tube that follows the same steps but without DRAQ5 added).
11. Let the sample incubate on ice in the DARK for 45 min.
12. Centrifuge 350 x g, 4ºC, 7 min, then carefully remove the supernatant.
13. Re-suspend the cells in 5 mL 1x PBS - 0.5% BSA, and then add 5 µL RNA Inhibitor. Submit to core in 15 mL Falcon tube. Prepare a 15 mL collection tube with 2 mL 1x PBS - 0.5% BSA already in the tube.

## 3) FACS (in PRBB) & Cryopreservation
14. Pre-chill chambers of FACS machine to 4ºC. (PRBB does it).
15. Sort at the slowest rate (high-purity) with less than 50 PSI at 4ºC. Gate for DRAQ5+ cells after filtering out low FSC-A debris.
16. After sorting, centrifuge 350 x g, 4ºC, 7 min, then carefully remove the supernatant. Add 898 µL 1x PBS - 0.5% BSA and 2 µL RNAse Inhibitor and transfer to a 2 mL Eppendorf.
17. Cryopreserve by adding 10% volume DMSO (100 µL DMSO) and immediately put the sample at -80ºC.

## 4) Thaw and Sample Submission (to CRG)
18. Thaw the sample on ice. (No big chunks!)
19. Centrifuge 350 x g, 4ºC, 7 min, then carefully remove the supernatant. (Probably you won't see the pellet, but it's there).
20. Cut the end of a pipette plastic tip and Re-suspend the cells in 99.5 µL 1 x PBS0.5% BSA, then add 0,5 µL RNAse Inhibitor.
21. Submit to the sequencing center (CRG) on ice.