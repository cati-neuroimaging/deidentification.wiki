Deidentification project to help deidentify DICOM header data with ease. Based on the "DICOM PS3.15 2022a - Security and System Management Profiles" from the DICOM Standard, it ensures that your data respect recommendation in terms of DICOM header deidentification.

# What this project does not do?

In term of anonymization, several things can be done to avoid identifying information in DICOM data. This projects helps for the deidentification of DICOM header, but other steps in data anonymization are not covered by this project.
- Defacing: in head imaging systems, it has been shown that it is possible to reconstruct a 3D version of subjects using anatomical images, and identify subject by face recognition. It is recommended to deface those images to avoid that, several project could help to do so.
- Data written in images: sometimes patient informations can be written in the image, as subject name in the image.

# Features

Deidentification project allows to deidentify DICOM files, folder containing DICOMs and DICOM archives. The default recommendation for DICOM standard is used to keep, remove, modify tags.
It is also possible to customize the deidentification process, by specifying tags to be kept or deleted. This configuration overwrite DICOM standard recommendation for corresponding tags.
