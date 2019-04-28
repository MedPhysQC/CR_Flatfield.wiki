# CR Flatfield Module

## Summary
This module is a simple implementation for flatfield image analysis.
Flatfield image analysis is meant to support a simple QC program.

## Status
Not released.

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)

* pylab
* numpy
* pydicom
* scikit-image
* matplotlib

## Acquisition protocol
It is assumed an attenuating medium such as a 2 mm Cu filter or 20 mm Al filter has been used to create the image.

## Selector

### input data
The analysis module expects either a dicom_series of dicom study, depending on the acquisition protocol.

### config
Several config.json files for analysis at dicom_series and dicom_study level are provided.

The config describes 3 different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts several tags from the analysed dicom file, that can be used to validate if the correct acquisition protocol has been used. The parameter "info" can be adjusted if more header information is needed.
* **qc_series** The actual image analysis.

### meta
<FIXME!>

### rules
PatientName, Modality, StationName, StudyDescription and/or SeriesDescription

## Analysis

The main routine does the following to process a list of dicom series objects:
-	First we read the ProtocolName (DICOM tag 0018,1030) (ProtocolName) 
-	<INCOMPLETE>

## Results
<FIXME!>