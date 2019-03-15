There two input configuration/model files for processing an observed spectrum to produce equivalent widths. The first is a table of physical line/band parameters intrinsic to the species, e.g., H I Balmer lines with indexed by an identifier string. The table contents are:
   1. Species: O2, H2O, HI, CH4, NH3
   1. ID: 656HIB, 720H2Oa, 889CH4...
   1. WVCntr in nm
   1. Strength in TBD units

A useful parameter that could be added is a citation for the source of the strength and possibly the wavelength center. Three files currently exist, with their contents focused on the type of astrophysical body associated with the bands and lines: Telluric_Bands.txt, Solar_Lines.txt, and Planetary_Bands.txt. An additional file might be Nebula_Lines.txt. Each file is functionally analogous to the Target files for Galaxies, Stars, etc. that I have for astrophysical objects. Since these parameters are fixed, the files are located in the /Spectrophotometry/Spectroscopy/ directory and are part of this repository.

The second table is tied to the EW extraction parameters and functions a processing configuration file. The closest analogy would be to a Plot Setup configuration file. It includes:
   1. Type: Whether the band/line is telluric, solar, or planetary
   1. ID: The band identifier string, e.g., 889CH4
   1. WV0: The beginning wavelength for the band measurement interval
   1. WV1: The ending wavelength for the band measurement interval 
   1. WVCont: The width of the reference continuum on each side of the measurement interval

Since this file is tied to the observations of a target, it's contained in the target's repository. The file name format also contains information about the target and the instrument configuration for which it is relevant.

A table of label and annotation information may be a good addition. Right now, when I label lines and bands on a spectral plot, those plot data are in the code.
