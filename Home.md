# Automated Prescription for Brain 3D MRSI

![](/apps/trac/sivic/raw-attachment/wiki/auto_mrsi_prescription/automatic_prescription_3d.jpg)

MRSI placement software has been developed to perform automated prescription of brain 3D MR spectroscopic imaging. It uses a directory of T1-weighted DICOM images as an input to the automated prescription algorithm and produces two files: sat_bands.dat and press_box.dat. 

The automated prescription algorithm and its application is described in (2). An older version of the technique was described in (1). Technical details of the implementation have been described in the dissertation titled "Automated Acquisition of Brain MRSI Data" by E. Ozhinsky (3). 

## Source Code

The source code can be checked out from the Subversion repository: 
    
    svn co https://sivic.svn.sourceforge.net/svnroot/sivic/auto_mrsi_prescription
    

You can browse it on the web at [source:auto_mrsi_prescription/trunk](/apps/trac/sivic/browser/auto_mrsi_prescription/trunk)

## Requirements

  * Matlab 2007a or later 
  * Image Processing toolbox 
  * Optimization toolboxes 
  * [OrthogonalSlicer](http://www.mathworks.com/matlabcentral/fileexchange/5934) package by by Laszlo Balkay 

## Documentation

The documentation below contains excerpts from the dissertation titled "Automated Acquisition of Brain MRSI Data" by E. Ozhinsky (3). 

  * [Abstract](AutoMrsiAbstract)
  * [Software](AutoMrsiSoftware)
  * [Algorithm](AutoMrsiAlgorithm)
  * [Pulse Sequence](AutoMrsiPulseSequence)

## Sample Data

A set of dicom images that can be used to generate MRSI prescription can be downloaded from the [sample_data](https://sourceforge.net/projects/sivic/files/sample_data/) directory in the "Files" section. 

## Contact

Please contact the author at eugene.ozhinsky(at)ucsf.edu if you have any questions. 

## References

  1. Ozhinsky E, Vigneron DB, Nelson SJ. Improved spatial coverage for brain 3D PRESS MRSI by automatic placement of outer-volume suppression saturation bands. Journal of magnetic resonance imaging : JMRI 2011;33(4):792-802. [PubMed Central](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3071575/) [Wiley](http://onlinelibrary.wiley.com/doi/10.1002/jmri.22507/full)
  2. Ozhinsky E, Vigneron DB, Chang SM, Nelson SJ. Automated prescription of oblique brain 3D magnetic resonance spectroscopic imaging. Magnetic resonance in medicine : official journal of the Society of Magnetic Resonance in Medicine / Society of Magnetic Resonance in Medicine 2012. [Wiley](http://onlinelibrary.wiley.com/doi/10.1002/mrm.24339/full)
  3. Ozhinsky E. Automated Acquisition of Brain MRSI Data. University of California San Francisco; 2012 [Download](https://sourceforge.net/projects/sivic/files/documents/ozhinsky_dissertation.pdf/download)
