# CR Flatfield Module

## Summary
This module is a simple implementation for flatfield image analysis.
Flatfield image analysis is meant to support a simple QC program (QC-light).

## Status
Not released.   
Successfully tested on Oldelft Bucky systems and Samsung Bucky systems (Amsterdam UMC, location AMC).
Previous versions were tested on Oldelft Bucky systems (LUMC) and a Philips system (Amsterdam UMC, location VUmc)

## CALL FOR VALIDATION AND FEEDBACK
More validation is desirable before release of this module. _Medical Physics staff of other hospitals than the ones mentioned above are invited to validate this module for local Bucky equipment and to provide feedback._ Feedback can be sent to c.denharder _at_ amsterdamumc.nl

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)

* numpy
* pydicom
* scipy
* matplotlib

## Acquisition protocol
Acquisition settings can vary between centers. Sample protocol for Oldelft bucky systems:   
Place a homogeneously attenuating medium such as a 2mm Cu filter or 20mm Al filter between x-ray tube and detector.
Create uniform images for all available detectors and all available ionisation chambers of those detectors, using the following settings:   

| small detector | wall detector | table detector |
| -------------- | ------------- | -------------- |
| 65 kV          | 85 kV         | 70 kV          |
| 500 mA         | 500 mA        | 320 mA         |
| 12 mAs         | AEC           | AEC            |
| large focus    | large focus   | large focus    |
| 1m FFD         | 1.5m FFD      | 1.5 FFD        |

## Selector

### input data
The analysis module expects either a dicom series or dicom study, depending on the acquisition protocol.

### config
A config.json file for analysis of the dicom_series is provided.

The config describes 2 different actions for the module:

* **acqdatetime** Extracts the correct date/time for the analysed dicom file. Does not take any parameters.
* **buckymain** The actual image analysis.

Parameters:   
* **protocoltag**: determines which dicom tag should be used for reading out the protocol name. This name will be used to prefix the result names (enables analysis at study level; otherwise results will be overwritten in case of multiple series). Commonly used dicom-tags:      
0x0018,0x1030 ProtocolName   
0x0008,0x103E SeriesDescription
* **ROIsize [%]**: specify the size of the five regions of interest, as percentage of the height/width of the image (default 18).

### meta
<FIXME!>

### rules
PatientName, Modality, StationName, StudyDescription and/or SeriesDescription

## Analysis

The main routine does the following to process a list of dicom series objects:
-	The ProtocolName is read from the configured dicom-tag 
-	Five regions of interest (roi) are placed as follows:   
[[images/roi_definitions.png]]   
The roi size can be altered in the config and is 18% of the image height/width by default.   
-	The following image quality parameters are calculated:
	*	for each roi: signal-to-noise ratio (SNR), defined as average pixel value divided by the standard deviation
	*	homogeneity based on the difference between the mean pixel value in all five roi's (=reference) and the mean pixel value in each individual roi. The maximum deviation should be below 10%.
	*	image thumbnail with superimposed rois.


## Results
Apart from the image quality parameters mentioned in the Analysis section, the following dicom tags are extracted if available:
*	0x0018,0x115E  Dose Area Product (DAP)
*	0x0018,0x1411  Exposure Index (EI)
*	0x0018,0x1405  Reached Exposure value (REX)
*	0x0018,0x1153  Exposure in uAs
*	0x0018,0x1152  Exposure in mAs
*	0x0018,0x0060  kVp
*	0x0018,0x1110  Source to Detector Image Distance (SID)
*	0x0018,0x1702  Collimator Left Vertical position
*	0x0018,0x1704  Collimator Right Vertical position
*	0x0018,0x1706  Upper Horizontal position
*	0x0018,0x1706  Lower Horizontal position
*	0x0018,0x1166  Grid
*	0x0018,0x7050  Filter
*	0x0018,0x1160  Filter
*	0x0018,0x1020  Software version
*	0x0018,0x700A  Detector ID
*	0x0018,0x700C  Date of last calibration
