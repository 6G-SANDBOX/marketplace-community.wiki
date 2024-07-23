TODO: Instructions on how to create an appliance from the .example






---

⚠️ Important when **updating** an existing appliance (building another image with packer and updating its yaml metadata):

- update `version` value in the metadata, so that OpenNebula clients are forced to update their cached metadata
- update `creation_time`, to current epoch time
- image metadata (`size`, `checksums`) must also be current
