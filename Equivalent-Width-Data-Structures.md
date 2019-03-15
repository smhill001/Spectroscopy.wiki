There two input configuration/model files for processing an observed spectrum to produce equivalent widths. The first is a table of physical line/band parameters intrinsic to the species, e.g., H I Balmer lines with indexed by an identifier string. The table contents are:
   1. Species: O2, H2O, HI, CH4, NH3
   1. ID: 656HIB, 720H2Oa, 889CH4...
   1. WVCntr in nm
   1. Strength in TBD units

A useful parameter that could be added is a citation for the source of the strength and possibly the wavelength center. Three files currently exist, with their contents focused on the type of astrophysical body associated with the bands and lines: Telluric_Bands.txt, Solar_Lines.txt, and Planetary_Bands.txt. An additional file might be Nebula_Lines.txt. Each file is functionally analogous to the Target files for Galaxies, Stars, etc. that I have for astrophysical objects. Since these parameters are fixed, the files are located in the /Spectrophotometry/Spectroscopy/ directory and are part of this repository.

The second table is tied to the EW extraction parameters. This is really a processing configuration file. The closest analogy would be to a Plot Setup configuration file.It includes:
   1. the measurement wavelength range (WV0, WV1), 
   1. the continuum reference width on each side of the measurement range (WVCont), 
   1. and the name of the physical reference file above. 
1. A table of label and annotation information. This should be separate from the physical parameters since these may be changed depending on the use case.
