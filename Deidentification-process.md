# Tag filtering

When DICOM file is deidentified, each tag element is checked to know if it has to be kept, deleted, or modified. The schema below explain how a tag is deidentified according to the project. Main parts are described under the image.

![deidentification_decision_tree](https://user-images.githubusercontent.com/27290853/159900278-30ee716b-83ad-4ca4-956a-a1bbeab0fb52.svg)

## Local configuration

The deidentification tool can be configured to keep/delete certain tags that may not be kept/deleted according to DICOM standard. This configuration then overwrite standard rules.

## Public tags

By default, all the public tags are kept, except those defined in the [confidentiality_profile.tsv](https://github.com/cati-neuroimaging/deidentification/blob/master/deidentification/config/confidentiality_profiles.tsv). This configuration contains "action" to apply on tag element. Those actions are defined [here]()

## Private tags

By default, all the private tags are deleted, except those defined in the [safe_private.tsv](https://github.com/cati-neuroimaging/deidentification/blob/master/deidentification/config/safe_private.tsv). Private tag are kept according to the private Creator value and tag element (see schema below)

![Schema_deidentification-Page-4 drawio](https://user-images.githubusercontent.com/27290853/160086817-e7115ddc-082b-4970-ba30-bcdbe4e13bb2.svg)

