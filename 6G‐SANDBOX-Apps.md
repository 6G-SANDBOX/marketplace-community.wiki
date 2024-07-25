# How to build existing Appliances
🧑‍🏭 This page might be incomplete. Admins will add more steps when they have some spare time ⌛ . If information is inaccurate or insufficient, please do not hesitate to contact them/us. Your feedback is greatly apreciated.

>[!NOTE] 
> The custom makefile of this repository is edited so that after appliance is created, a script moves it to `$DIR_APPLIANCES` and updates `$DIR_METADATA`. This is useful for us to update the https://marketplace.mobilesandbox.cloud:9443/appliance in real time, but you probably won't need those steps.
> Feel free to delete line `packer/update_metadata.sh "${DISTRO_NAME}" "${DISTRO_VER}" ${@}` of file `community-apps/Makefile` if you are not building appliances in a workspace with a Marketplace web server.
> Variables `$DIR_APPLIANCES` and `$DIR_METADATA` can be modified from file `community-apps/Makefile.config` and are used in the custom script `community-apps/makefile_config/packer/update_metadata.sh`.

1. i dont remember, you need to build the original distro image first form one-apps, but i need to check how do you check which one was it not from memory

# How to create your own Appliance
Schematic and incomplete list. Still Work in Progress

### Appliance building code
1. Add your appliance name to makefile_config
2. Copy `community-apps/packer/.service_example/` and rename it as `community-apps/packer/service_<yourappliance>/`.
3. Rename file `community-apps/packer/service_<yourappliance>/example.pkr.hcl` as `service_<yourappliance>`. Modify it so that it renaming any *example* reference, and so that it imports all the necessary files into the building image.
4. In file `community-apps/packer/service_<yourappliance>/variables.pkr.hcl` modify variable `appliance_name` with `service_<yourappliance>`
5. Now copy `community-apps/appliances/.example/` and rename it as `community-apps/appliances/<yourappliance>/`
6. Modify script `community-apps/appliances/<yourappliance>/appliance.sh` with all needed steps to configure your appliance.
    - Script is separated into sections install, configure and bootstrap. Install are the steps executed when building the image, configure when raising the VM in a site, and bootstrap anytime the VM reboots.
    - Before the install section of the script runs, you can add files to the building image from the packer file.

Finally, run
`make <yourappliance>[version]`

If your makefile runs update_metadata.sh, do not build the image until you have a metadata file first

### Appliance metadata

1. Copy `appliances/service/.example.yaml`, rename it as `appliances/service/service_<yourappliance>.yaml` and modify it.
2. Add a custom logo to `logos/`


---

⚠️ Important when **updating** an existing appliance (building another image with packer and updating its yaml metadata):

- update `version` value in the metadata, so that OpenNebula clients are forced to update their cached metadata
- update `creation_time`, to current epoch time
- image metadata (`size`, `checksums`) must also be current
