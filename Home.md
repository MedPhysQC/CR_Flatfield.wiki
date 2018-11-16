# # Welcome to the CR_Flatfield wiki!

# Summary

This module is a simple implementation for flatfield image analysis.
Flatfield image analysis is meant to support a simple QC program.



# Acquisition protocol

It is assumed an attenuating medium such as a 2 mm Cu filter or 20 mm Al filter has been used to create the image.

# Description

The main routine does the following to process a list of dicom series objects:
-	First we read the ProtocolName (DICOM tag 0018,1030) (ProtocolName) 
-	<INCOMPLETE>