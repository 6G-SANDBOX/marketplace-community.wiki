# How to build existing Appliances

>[!NOTE] 
> The custom makefile of this repository is edited so that after appliance is created, a script moves it to `$DIR_APPLIANCES` and updates `$DIR_METADATA`. This is useful for us to update the https://marketplace.mobilesandbox.cloud:9443/appliance in real time, but you probably won't need those steps.
> Feel free to delete line `packer/update_metadata.sh "${DISTRO_NAME}" "${DISTRO_VER}" ${@}` of file `community-apps/Makefile` if you are not building appliances in a workspace with a Marketplace web server.
> Variables `$DIR_APPLIANCES` and `$DIR_METADATA` can be modified from file `community-apps/Makefile.config` and are used in the custom script `community-apps/makefile_config/packer/update_metadata.sh`.

1. i dont remember, you need to build the original distro image first form one-apps, but i need to check how do you check which one was it not from memory

# How to create your own Appliance
Schematic and incomplete list. Still Work in Progress

1. Add your appliance name to makefile_config
2. Appliance building code is 
Copy `community-apps/packer/.service_example` and `community-apps/appliances/.example` and take them as templates
4. In `community-apps/packer/service_<yourappliance>` modify the variables file, rename `example.pkr.hcl` as `<yourappliance>.pkr.hcl` and modify it if you need to.
5. Do the serious configuration in `community-apps/appliances/<yourappliance>/appliance.sh`
6. Write the metadata file at `appliances/service/<yourappliance>.yaml`

`make <yourappliance>[version]`


---

⚠️ Important when **updating** an existing appliance (building another image with packer and updating its yaml metadata):

- update `version` value in the metadata, so that OpenNebula clients are forced to update their cached metadata
- update `creation_time`, to current epoch time
- image metadata (`size`, `checksums`) must also be current
