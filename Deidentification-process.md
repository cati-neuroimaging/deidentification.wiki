# Tag filtering

## General principle

### Public tags

By default, all the public tags are kept, except those defined in the [confidentiality_profile.tsv](https://github.com/cati-neuroimaging/deidentification/blob/master/deidentification/config/confidentiality_profiles.tsv).

This configuration contains "action" to apply on tag element. Those actions are defined [here](https://dicom.nema.org/medical/dicom/current/output/html/part15.html#table_E.1-1a)

### Private tags

By default, all the private tags are deleted, except those defined in the [safe_private.tsv](https://github.com/cati-neuroimaging/deidentification/blob/master/deidentification/config/safe_private.tsv). Private tag are kept according to the private Creator value and tag element (see schema below)

![Schema_deidentification-Page-4 drawio](https://user-images.githubusercontent.com/27290853/160086817-e7115ddc-082b-4970-ba30-bcdbe4e13bb2.svg)

It is possible to add private tags in configuration profile to keep tags that must be deleted by Standard DICOM. As a private tag could be use by different constructor for different data, it is important to specify with each private tag, the *Private Creator* value corresponding.

More informations about private tags in DICOM standard in "[Private Data Element](https://dicom.nema.org/dicom/2013/output/chtml/part05/sect_7.8.html)"

### Private Creator tags

Those tags defined a block of Data Elements and give them a label, to identify all Data Elements in the block. The private Creator tag value is specific of the system uses during the acquisition.

If a Private Creator tag is specified in the configuration profile, the action corresponding is applied to all the Data Elements in the corresponding block.

## Deidentification project

When a DICOM file is being deidentified, each tag element is checked to know if it has to be kept, deleted, or modified. The schema below explains how a tag is deidentified according to the project. Main parts are described under the image.

![Schema_deidentification-MainDecision drawio](https://user-images.githubusercontent.com/27290853/187931947-43268fb1-6868-4801-8eed-704486ef6a75.svg)

### Local configuration

The deidentification tool can be configured to keep/delete specified tags that may not be kept/deleted according to DICOM standard. This configuration then overwrite standard rules.
