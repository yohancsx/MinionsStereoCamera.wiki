# Camera and Light Calculations
The code for the camera and Light Calculations can be found in [here](https://github.com/yohancsx/MinionsStereoCamera/tree/main/InternshipFiles), in the matlab.mlx files. 
You will likely need at least matlab version 2019 to run the code, as well as the image processing toolbox.
Furthermore, additional information on how the calculations were made are available in the PowerPoints, 
but some relevant/important info is linked below:

## Relevant Papers and websites

Stereocamera masters thesis: https://drive.google.com/file/d/1ih66JPZz-Byb4DNsbhSPkte7AmREVm2i/view?usp=sharing 

Short project one page intro: https://drive.google.com/file/d/1qHxlBKr5Z2ucKBis2xerKk-szFOdcHKg/view?usp=sharing 

Longer project proposal: https://drive.google.com/file/d/1ih66JPZz-Byb4DNsbhSPkte7AmREVm2i/view?usp=sharing 

Papers on particle flux rate: 
https://doi.org/10.3389/fmars.2019.00834 (sinking flux estimates)

Marine particle dynamics : sinking velocities, size distributions, fluxes, and microbial degradation rates (mit.edu) (marine fluxes phd thesis)

https://aslopubs.onlinelibrary.wiley.com/doi/pdf/10.4319/lo.2010.55.5.2085 (sinking flux estimates)

http://www.int-res.com/abstracts/meps/v468/p57-69/ (marine snow videorecorder)

https://aslopubs.onlinelibrary.wiley.com/doi/pdf/10.1002/lom3.10341 (low cost PTV particle)

https://aslopubs.onlinelibrary.wiley.com/doi/abs/10.4319/lo.2003.48.2.0843 (light scattering marine)

https://www.tos.org/oceanography/assets/docs/10-3_gardner.pdf (old particle flux article)

https://www.nature.com/articles/s41598-020-60424-5 (sinking flux new article)

https://www.researchgate.net/publication/340662536_Parametric_Design_of_Underwater_Optical_Systems (design of underwater optical systems)

https://ieeexplore.ieee.org/document/5770266 (flat refractive geometry SVP)

https://play.google.com/books/reader?id=rnDeKgAAAEAJ&pg=GBS.PA16 (chapter 1)

https://www.largeformatphotography.info/articles/DoFinDepth.pdf (depth of field calculations)

https://github.com/gidobot/UWOpticalSystemsDesignTools (interesting tool)


http://www.dfisica.ubi.pt/~hgil/Fotometria/HandBook/ch07.html 

https://aslopubs.onlinelibrary.wiley.com/doi/epdf/10.4319/lo.2003.48.2.0843

https://depts.washington.edu/mictech/optics/me557/Radiometry.pdf

http://hyperphysics.phy-astr.gsu.edu/hbase/vision/efficacy.html 

https://www.nature.com/articles/s41598-020-60424-5 (marine snow sinking Omand)

https://www.nature.com/articles/s41467-021-22994-4 (marine snow shapes and such)

https://agupubs.onlinelibrary.wiley.com/doi/epdf/10.1029/JC094iC01p00931 

https://www.nature.com/articles/s41598-020-60424-5 (omand particle fluxes)

https://aslopubs.onlinelibrary.wiley.com/doi/abs/10.4319/lo.2009.54.6.1951 (particle sizes phytoplankton)

https://www.sciencedirect.com/science/article/pii/S0967063704000433casa_token=PJuyPGosPNoAAAAA:pEMYIvsZc4hLDmPMCNxk_qiP20oRAGzW7xc38IDf3eAgaGChSvlm7Xah5I1RIVD_4lZ156ZiOQ (particle size dist and fluxes)

https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2017GB005710 (size ballast temp vs flux)

https://aslopubs.onlinelibrary.wiley.com/doi/abs/10.4319/lom.2012.10.329 (estimate sinking flux size dist)

https://aslopubs.onlinelibrary.wiley.com/doi/abs/10.4319/lo.1972.17.3.0327 (size dist particles in ocean)

https://www.sciencedirect.com/science/article/abs/pii/0198014984900888 (size spectra deep ocean)

https://www.sciencedirect.com/science/article/pii/096706379390129Q (abundance large particles)

https://www.sciencedirect.com/science/article/pii/S0967063797000290 (monterey bay size spectra)

https://www.sciencedirect.com/science/article/pii/S0065288108604915casa_token=RldrX5EB1RwAAAAA:-3Elyg_H1Icjwjmjh9RMeVjb0cxM0CHA6JR0W1YQlbb95nCCZ7fxVwptI8fBtI6i8sIlmI1IZg (particulate organic matter)

https://www.sciencedirect.com/science/article/pii/S0967063719302821 deepPI

https://www.sciencedirect.com/science/article/pii/S2468067218300919 (marine cameras)

https://ieeexplore.ieee.org/abstract/document/5603538 (pressure tolerant systems)

https://www.int-res.com/abstracts/esr/v13/n3/p231-243/ (shark cam thingy)

https://ieeexplore.ieee.org/abstract/document/7003077?casa_token=bGnjJ3lNCyYAAAAA:677Bfa_2F-GdiqFlZqLL7T0oZXW9EOkAW1jHvJQ3eCWub_ix0BPAPHa9GeICepIjOSf3Xob (seestar MBARI)

Planktoncam https://besjournals.onlinelibrary.wiley.com/doi/full/10.1111/2041-210X.13441

Flow estimation https://journals.ametsoc.org/view/journals/atot/aop/JTECH-D-20-0115.1/JTECH-D-20-0115.1.xml 


# Experimental section
The [experimental section](https://github.com/yohancsx/MinionsStereoCamera/tree/main/Experimental) has some additional housing designs (for a power boost board and for an esp32 based board with integrated camera), a general housing design, the initial housing designs, and the datasheets for some electronics components that could be used to create a better power board for the project. An integrated board would have a boost converter to take the lipo battery 3.7 volts up to 5v at 1A for the microcontroller, camera and lights and also have an integrated timer module. If the board also had a microprocessor chip (some kind of AVR or ESP based microprocessor) built in then it would reduce the need to purchase an extra component. This type of board would greatly reduce the size of future similar projects, and allow for the integration of several components onto a single board. 

# Conclusion
This project involves the combination of several areas of engineering, 3D design and manufacturing, light and camera engineering and electronics/mechatronics. The documentation in this guide has been made such that someone without a lot of engineering knowledge can replicate the project, however, someone with engineering knowledge could also improve the project significantly. Firstly the major improvement could be to the power system. designing a resin-printable housing capable of holding the LIPO batteries without risk of them exploding or puncturing would be the first major improvement, and make the wiring and manufacture easier, as well as significantly cut down on the cost. Secondly, integration of all the electronics components onto a single board (or more consolidated system) could cut down on the amount of wirings and housing. Next, the housing design could be improved and tested to ensure that the housings will seal properly, and resin fill better (especially around the lens and O-ring), the housings could also be made better so that access of the camera lens could be easier. Overall, the designed system has a great potential for applications even outside the stereo-capture of particle images, and various housings could be made and integrated around the core power system if the base technology is improved upon and proven to work. This type of low-cost easily manufactured and replicable technology could be very useful for various monitoring tasks. 