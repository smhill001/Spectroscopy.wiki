I need to have two primary input configuration/model files for processing an observed spectrum to produce equivalent widths:
1. A table of physical line/band parameters intrinsic to the species, e.g., H I Balmer lines with identifiers, center wavelength, and line strength as a minimum. Several files by general target area should exist, e.g., Telluric_Bands.txt, Solar_Lines.txt, and Planetary_Bands.txt. Additional items might be more descriptive names, group identifiers such as "solar/stellar" etc. This is the equivalent of the "Target Parameters" files I have for stars, galaxies, etc.
   1. Type: Telluric H20, Telluric O2, Stellar HI Balmer, Stellar HI Paschen, Planetary CH4, Planetary NH3
   1. ID: 656HIB, 720H2Oa, 889CH4...
   1. Label:
   1. Species:
   1. WVCntr:
   1. Strength:
1. A table of label and annotation information. This should be separate from the physical parameters since these may be changed depending on the use case.
1. A table of EW extraction parameters including: the measurement wavelength range (WV0, WV1), the continuum reference width on each side of the measurement range (WVCont), and the name of the physical reference file above. This is really a processing configuration file. The closest analogy would be to a Plot Setup configuration file.