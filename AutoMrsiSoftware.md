# Software

## Introduction

The goal of this project was to develop, implement and validate techniques to automate the prescription of MRSI examinations, as well improve the coverage of the brain and consistency of prescription without compromising the quality of the data. 

Implementing the automated prescription algorithms, described in the following chapters, and obtaining data with the new protocols required adding complex features to several software components. The MRSI pulse sequence was modified to add support for novel outer-volume suppression (OVS) schemes and an ability to load externally generated prescription geometry. Dualband radiofrequency (RF) suppression pulses were added to the pulse sequence to allow for more complex OVS configurations. The automated scan prescription software was integrated into the scanner user interface to be used during a patient examination. Data transfer, processing and visualization pipeline were modified to accommodate processing of the data, acquired with the new automated protocols. Development of those features and ensuring their seamless interoperability was a significant part of this dissertation work. 

## Pulse Sequence Considerations

Acquiring high quality MRSI data is not easy. Many factors and limitations need to be considered and addressed in order to develop appropriate pulse sequences and protocols for MRSI. Most of the features of the MRSI pulse sequences are interrelated. That means that improving one aspect of acquisition may require a compromise in another. To achieve clinically acceptable results, a delicate balance between those factors must be found. Among those factors are: 

  * Fat. As mentioned earlier, fatty or lipid tissues are commonly found under the skin throughout the body, including the scalp. The ringing artifact from subcutaneous lipids affects the spectra within the brain, and, if not sufficiently suppressed, makes it impossible to quantify the metabolites of interest. At the same time, lipids may be present in necrotic tissues of a tumor. Their presence has been shown to be a potential biomarker for tumor malignancy (28). Lipid suppression methods have been discussed in detail in the previous chapter. 
  * Water. Water is the most prevalent MR-visible compound within the brain. MR signal of water molecules is a foundation of most of the MR Imaging acquisitions, but is a problem for MR spectroscopy. If not suppressed, the large water peak causes baseline distortions and obscures small signals at other resonances. Methods for water suppression were mentioned in Chapter 2. 
  * Signal to Noise Ratio. SNR measures how the intensity of the acquired MR signal compares to the level of the noise. The motion of electrons within the body, the imperfections within the coil and electronics of the scanner and the radio waves from outside the scanner are among the main factors, causing noise in the data. If the peaks of interest cannot be reliably detected above the noise floor, they cannot be accurately quantified. SNR is proportional to the square root of the total acquisition time and to the size of the voxel. Because of that, SNR could be improved by scanning the same tissue multiple times and averaging the results, or by using larger voxels. On the other hand, accelerating the acquisition or increasing the resolution leads to loss in SNR. Acquiring data with a multi-channel RF coils can also help improve SNR. 
  * Acquisition Time. Acquiring high-resolution data with large field of view requires long acquisition times. Accelerated techniques, such as echo-planar spectroscopic imaging, described in chapter 2 can accelerate the acquisition, but result in worse SNR of acquired data. A clinical exam consists of a number of anatomic, functional and metabolic imaging sequences and must take into consideration patient comfort and cost. Typical clinical exams are scheduled in 30 or 60 min slots, while clinical research exams can be up to 90 minutes long. The patient has to lie perfectly still during the acquisition of each image series, which is especially difficult in the case of longer acquisition times. Any motion during the scan can significantly compromise the data quality. 
  * Resolution. Achieving higher spatial resolution is desirable since it allows better characterization of the extent of disease and its heterogeneity. It also reduces the ringing artifact of the subcutaneous fat. Increasing resolution adversely affects SNR and increases acquisition time. 
  * B0 inhomogeneity. Variation of the main magnetic field (B0) within a voxel leads to peak widening and loss of SNR. The oral and nasal cavities, ear canals and sinuses cause significant nonlinear variations of the local magnetic field, especially in the anterior and inferior parts of the brain. 
  * B1 variation. The power of RF from the excitation pulses varies due to the inhomogeneity of the transmit coil profile and attenuates within the tissue. This causes variation of the achieved flip angles and results in sub-optimal SNR, water and lipid suppression. 
  * Phase. Phase of the signal varies between voxels within the brain due to variation in the magnetic field. It also varies between the signal from different channels of a multi-channel receive coil. Consistent phase is needed for interpretation and quantification of spectra, and, in case of multi-channel data, to avoid SNR loss due to the signals from different channels canceling each other. 
  * Multiple channels. Combining the data from multiple channels significantly increases the SNR throughout the brain and, with the use of parallel imaging is able to reduce acquisition times. Both of these require phase and sensitivity profile information for each coil element for a given subject. 
  * Echo Time (TE) is an important parameter of spin-echo-based pulse sequences, as described in chapter 2. Shorter echo time allows to detect more metabolites, such as myo-inositol, glutamine and glutamate. It also results in higher water and lipid signals and uneven baseline from the contributions of the macromolecules. 
  * SAR. Specific Absorption Ratio reflects the heating of the tissue due to the RF energy deposited. Keeping SAR within the safe limits often requires limiting the number and power of RF pulses or increasing the repetition time, which, in turn, leads to the increase in the total acquisition time. This is especially a problem on the high-field scanners and when using complex RF pulses for excitation or suppression of water and lipids. 
  * Brain Coverage. The MRSI exam needs to cover the complete lesion and as much as possible of the apparently healthy tissue that may still exhibit signs of metabolic abnormality. Increasing the field of view results in longer acquisition times and increases the risk of lipid contamination and problems due to the inhomogeneity of the main magnetic field (B0) and radio-frequency excitation (B1). Achieving high brain coverage while using outer-volume suppression (OVS) to suppress the lipid signal requires complex OVS configurations with a large number of saturation bands. 
  * Prescription. MRSI acquisition is controlled by dozens of parameters, including placement of the selected volume and OVS bands, shimming currents, etc. Choosing optimal parameters that result in high quality data for a particular subject requires a skilled operator and can take a long time. Suboptimal prescription often results in poor data quality and incomplete coverage of the lesion. Automating the prescription while improving brain coverage, without sacrificing acquisition time, resolution or data quality are the main goals of this work. 

## Pulse Sequence Development

Commercial pulse sequences allow both single voxel and 2D/3D MRSI. Different versions of the pulse sequence are customized for acquiring data from brain, prostate and breast. The data is reconstructed on the scanner itself. For single-voxel datasets an image with the graphical representation of the spectrum is created. Multi-voxel reconstruction produces image files that encode spectral data within the pixel data for transmission and storage. Special software, available on the scanners and imaging workstations is required to visualize the spectral data. The reconstruction and processing parameters are hard-coded and cannot be customized. 

Over the years UCSF researchers have added many features to the branches of the product pulse sequences. Among them were Very Selective Suppression (VSS) bands, BASING scheme for lactate editing, spectral spatial RF pulses, 2D-j technique to detect additional metabolites and accelerated acquisitions using reduced k-space, parallel imaging and echo-planar techniques. Some of these features have been incorporated by the vendor into the product sequence and are now available on clinical scanners around the world. 

The software development toolkit is provided to institutions that have research agreements with the vendor. Pulse sequences are developed in a custom programming language that is preprocessed into C-code. The preprocessor expands macros, pulls sections of the code, specified by the "include" statements and generates two sets of source files: one for the Linux-based console computer and the other one for the embedded computers, responsible for pulse generation, data acquisition and real-time control over the sequence being run. The toolkit also handles the conversion and transfer of variables and data structures between those systems. The executable and object files, produced from the C-code can be installed on the MRI scanner, running in a "Research" mode. 

For this project I have developed a number of new features in the MRSI pulse sequence, including externally prescribed OVS bands, dualband VSS pulses, octagonal OVS scheme and externally prescribed PRESS box. 

## Externally Prescribed OVS bands

The automated prescription algorithms were implemented as a software module, separate from the pulse sequence running the scan. This provided flexibility in the choice of programming language and computing resources. It also allowed the prescription software to use the anatomical images of the patient, acquired during the MRI/MRSI exam and to provide a user interface for visualization of generated prescription. 

Development and implementation of an automated prescription of outer-volume suppression (OVS) bands has required the MRSI pulse sequence to support loading the geometric parameters of these bands from a file rather than from a graphic prescription. 

The product pulse sequence had support for 6 fixed saturation bands at the edges of the ROI and up to 6 saturation bands, graphically prescribed by the operator. This was insufficient for implementing a robust OVS scheme. Hence the sequence was modified to include up to 16 additional VSS pulses. These pulses could be used in combination with both the fixed and graphically prescribed saturation bands. 

A user control variable, toggled by the operator on the scan prescription screen, controlled loading of the externally prescribed OVS band parameters into the pulse sequence. These parameters were saved by the prescription software as an ASCII text file with a name of "sat_bands.dat" in a special directory on the scanner's hard disk and were loaded by the pulse sequence before the start of the acquisition. 

Below is the example of the externally generated saturation band prescription file. The first line indicates the number of saturation pulses to use. Each subsequent line contains parameters of one saturation pulse. The parameters include α, β – Euler angles of the normal vector to the sat band, d – distance from origin to the mid-plane of the band, t – thickness of band, w – width of the pair of bands for dual-band pulses. If w = 0, a single-band pulse is used. 
    
    9
    1.570796 -1.326038 121.171225 45.000000 0
    1.570796 1.542745 65.054501 45.000000 0
    1.570796 0.673211 63.006700 45.000000 0
    1.570796 -0.234809 76.120524 45.000000 0
    0.407685 1.570796 66.226700 45.000000 0
    -0.390754 1.570796 83.598588 45.000000 0
    2.733907 1.570796 64.848054 45.000000 0
    3.532346 1.570796 82.210059 45.000000 0
    1.570796 3.232481 38.891777 45.000000 0
    

_Example of the file format for OVS band prescription._

![](images/sat_band.png)

_Parameters of a saturation band._

The scanner software operates with the coordinates in several coordinate systems. Coordinates in the patient coordinate system (L - left, P - posterior, S - superior) do not depend on the table position. The physical coordinate system has the origin in the isocenter of the magnet. If D is the distance from the origin to the sat band in the patient coordinate system, in the physical coordinate system it would be L = D + cos(β) Δ, where Δ is the table position. 

The scanner also supports multiple logical coordinate systems and allows "slice" rotation matrix to be loaded into the hardware. When gradient pulses are played out all the amplitudes are automatically converted into physical coordinates. For the externally prescribed saturation pulses, the matrix can be expressed as: 
    
    cos α cos β       - sin α           cos α sin β
    sin α cos β         cos α           sin α sin β
    -sin β              0               cos β
    

All the saturation bands become orthogonal to the Z axis in their respective logical coordinate systems. The logical Z gradient strength required to achieve the specified band thickness and the frequency offset to place the band at the specified distance from origin are then calculated. 

Each OVS pulse is followed by a crusher gradient pulse, intended to dephase the excited spins. In the areas of saturation band overlap, the spins experience two or more sets of excitations and crushers. To prevent stimulated echoes in those areas, the X, Y, and Z gradients of the crusher pulses were made to follow offset cosine envelope patterns. This was based on the work by Henning et al. and ensures that no two bands had exactly the same combination of crusher amplitudes. 

## Dualband VSS Pulses

Achieving a selected volume of a complex shape requires many OVS bands. There is a limit, however, on the length of the OVS pulse train due the loss of effectiveness of the pulses with the increase of the delay between the pulse and the excitation. To create more bands with the pulse train of the same length, dualband pulses can be used. A single dualband VSS pulse can generate two parallel saturation bands. 

Cosine-modulated dualband pulses were first implemented for brain 3D MRSI pulse sequence by Joseph Osorio, based on the work of Charles Cunningham and Adam Kerr in John Pauly’s group at Stanford University. Multiplying a waveform by a cosine function results in doubling of the excitation profile after the Fourier transform: 

![](images/cos_mod_eq.png)

The distance between the pulses is determined by the modulation frequency. 

In the previous work, the dualband pulses were implemented as a part of the fixed ROI-edge OVS scheme. In the present project, any of the 16 additional OVS pulses could be made dualband. This allowed for more flexibility in the design of the OVS scheme. 

The drawback of the cosine-modulated VSS pulses is that they require double of the B1 of a single-band pulse to achieve the same flip angle. This could be achieved by doubling the amplitude of each pulse. This does, however, often lead to exceeding the peak power limit of the scanner's RF amplifier. 

The necessary increase in B1 can be also achieved by stretching the pulse in time, while keeping the amplitude the same. While it negates some of the benefits of the dualband pulses, there is still a significant time savings due to the time required for crusher gradients and intervals between pulses. 

## Externally Prescribed PRESS box

Loading the externally prescribed PRESS box works in a similar manner to loading the sat band configuration. When the operator toggles a control variable "read_box," the pulse sequence looks for a file, called "press_box.dat" in a special directory. 

The file is expected to be in an ASCII text format and to contain 3 lines. The first line specifies the L, P and S coordinates of the center of the PRESS volume, separated by whitespace. The second line contains the X, Y and Z dimensions of the PRESS volume. The third line contains the rotation angles (α, β, γ) of the PRESS volume around L, P and S axis. 
    
    2.031139  -26.312620   17.098119
    89.685463  124.225689  62.062219
    0.090888   0.000000    0.000000
    

_Example of the PRESS box prescription file_

The angles of rotation are used to calculate the slice orientation matrix that is loaded into the hardware during the excitation: 
    
    cos γ cos β    cos γ sin β sin α - sin γ cos α     cos γ sin β cos α + sin γ sin α
    sin γ cos β    sin γ sin β sin α  + cos γ cos α    sin γ sin β cos α - cos γ sin α
    -sin β         cos β sin α                         cos β cos α
    

The S coordinate of the PRESS box center determines the position of the patient table, so that the PRESS box ends up in the same axial plane as the magnet isocenter. The coordinates or the PRESS box center are then converted to the logical coordinate system using the table position and the rotation matrix, calculated earlier. They are used to determine the center of the field of view by modifying the offsets for the phase encoding gradients. 

## Automated Prescription Software on the Scanner

![](images/mp_screenshot.jpg)

_Automated prescription software running on the scanner console._

The automated prescription software relies on a custom computing infrastructure that was developed in our laboratory by Jason Crane. The application, implemented in Matlab is compiled into an executable for the Linux operating system and installed on the scanner console computer. 

Pressing one of the custom tool buttons on the scanner console invokes a "More Software" menu that lists the research software packages installed on the scanner. A custom Data Browser graphical user interface (GUI) is used to select images that are required for the automated prescription software to run. This tool prompts the user to select an image series in the scanner "Browser" and allows the user to specify options for running the custom software. While the software is running, the console output is displayed within the Data Browser window. If the software encounters an unresolvable problem, the Data Browser provides the user with diagnostic information about the problem. The software being run can display its own GUI for interaction with the user. 

Our software library also provides an option to run the application on the scanner host machine, on its Volume Reconstruction Engine, or on the department's high-performance computing grid. In the latter case, the library handles copying image data to and from the scanner file system. If the application generates images, these can be imported into the scanner database and become part of the patient exam. 

The automated prescription software uses custom routines to visualize image data and the configuration of OVS bands and PRESS volume in 3D during optimization. These allow the user to see the changes to the prescription while the algorithm is working. For the final review of the prescription, a 3D image volume is generated with OVS bands and PRESS volume embedded into the pixel data. It is displayed using an interactive 3D visualization tool OrthogonalSlicer (L. Balkay, Univ. of Debrecen, Hungary) that allows the user to scroll through axial, sagittal and coronal slices of the image volume. The application generates OVS and PRESS prescription files that are read by the pulse sequence and subsequently transferred from the scanner together with the spectroscopy raw files. 

## Shimming

The product MRSI pulse sequence supports manual linear shimming and automatic linear shimming. Additionally, there is an option to turn off linear shimming and run a separate high-order shimming sequence. It performs a fast spiral proton-density acquisition of a large field of view within the scanner bore and launches the shim optimization GUI. The user can then manually outline the area over which the shim would be optimized. There is an option to load the parameters of a previously prescribed MRS ROI, change the shape of the ROI and tilt the ROI around the RL axis. After calculating the shim, the software displays the predicted root mean square variation of the main magnetic field and allows the calculated shim currents to be downloaded to the hardware. 

To further automate the shimming process, I have added the "Load Oblique ROI" button. It works similarly to "Load MRS ROI," but loads the PRESS box coordinates from the prescription file, generated by the "MRSI Placement" software. It also sets the oblique angle in the shimming routine to that of the MRSI prescription and sets the ROI shape to "Oval." If necessary, the operator has an option to adjust the shim ROI after it has been loaded. 

![](images/shim.png)

_Shim GUI with "Load Oblique ROI" feature._

## Data Processing and Visualization Pipeline

Our laboratory uses an advanced data processing pipeline to reconstruct, process, quantify and visualized MRSI data. This pipeline was developed over the years and consists of a number of software components that are linked with batch scripts. A high performance computing cluster is used for concurrent processing of multichannel data. The pipeline allows the operators to easily process datasets, acquired with standard parameters, while allowing the researchers to experiment with novel acquisition and processing technique. The data processing pipeline had to be modified to allow the processing of the oblique 3D MRSI datasets with extended coverage that are acquired with the automated protocols. The data processing script has first to detect the type of OVS scheme that was used. This is necessary because the parameters of the additional OVS bands were not recorded in the raw data header. The script parses the control variable file, produced by the pulse sequence and looked for the variables, controlling octagonal selection and externally prescribed OVS bands. 

If an octagonal OVS scheme is detected, additional bands are generated, based on the same algorithm that the pulse sequence used, and added to the data descriptor file. If externally prescribed bands were used, their parameters are converted from the saturation band prescription file, transferred from the scanner, and are added to the data descriptor file. 

Unlike conventional MRSI acquisitions, where the PRESS volume rarely extends beyond the brain tissue, automated MRSI protocols use a much larger PRESS box that usually overlaps with the lipid area, covered by the saturation bands. Reliable quantification of metabolites requires that those areas be excluded from analysis. For that purpose, the processing script generates masks of the PRESS volume and of the area, not covered by the OVS bands. Those masks are combined to a final voxel mask that is used to select the voxels, used for metabolite quantification. 

Finally, the new protocols required changes in the visualization software, to be capable of rendering datasets with oblique orientation and large number of OVS bands. Correct rendering of the OVS bands is necessary for the radiologists to determine whether missing or attenuated peaks are due to the disease, effects of therapy or due to outer-volume suppression. Based on those requirements, the SIVIC visualization application was adopted for visualization of MRSI data and generation of secondary capture images for radiological interpretation. 

![](images/sivic_t7544.png)

_SIVIC software showing an MRSI dataset, acquired with automated prescription._

The work on data processing was performed in close collaboration with Dr. Sarah Nelson, who developed most of the utilities for processing of imaging and spectroscopy data, Dr. Jason Crane and Beck Olson, who developed and maintained software and scripts for data processing and visualization. 
