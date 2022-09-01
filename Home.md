Deidentification project helps deidentify DICOM header data with ease. Based on the "[DICOM PS3.15 2022a - Security and System Management Profiles](https://dicom.nema.org/medical/dicom/current/output/html/part15.html)" from the DICOM Standard, it ensures that your data respect recommendation in terms of DICOM header deidentification.

# What this project does not do?

In terms of anonymization, several things can be done to avoid identifying information in DICOM data. This project helps deidentify DICOM header, but other steps in data anonymization are not covered by this project.
- Defacing: in head imaging, it has been shown that it is possible to reconstruct a 3D version of subjects using anatomical images, and identify subjects by face recognition. It is recommended to deface those images to avoid that.
- Data written in images: sometimes patient information can be written in the image, such as the subject name in the image.

# Features

The deidentification project allows for deidentifying DICOM files, folders containing DICOMs, and DICOM archives. The DICOM standard's default recommendation is to keep, remove, or modify tags.
It is also possible to customize the deidentification process, by specifying tags to be kept or deleted. This configuration overwrites DICOM standard recommendations for corresponding tags.
