# How to build appliances
This 

>[!NOTE] 
> The custom makefile of this repository is edited so that after appliance is created, a script moves it to `DIR_APPLIANCES` and updates `DIR_METADATA`. This is useful for us to update the https://marketplace.mobilesandbox.cloud:9443/appliance in real time, but you probably won't need those steps.
>Feel free to delete line `packer/update_metadata.sh "${DISTRO_NAME}" "${DISTRO_VER}" ${@}` of file `community-apps/Makefile`.

1. First of all, after cloning (with the one-apps repository as submodule), edit in `community-apps/makefile_config` variables `DIR_APPLIANCES` and `DIR_METADATA`.  These variables are used in the custom script `community-apps/makefile_config/packer/update_metadata.sh`. Remove the script from `community-apps/makefile` if you don't want to use it

2. Add your appliance name to makefile_config
3. Copy `community-apps/packer/.service_example` and `community-apps/appliances/.example` and take them as templates
4. In `community-apps/packer/service_<yourappliance>` modify the variables file, rename `example.pkr.hcl` as `<yourappliance>.pkr.hcl` and modify it if you need to.
5. Do the serious configuration in `community-apps/appliances/<yourappliance>/appliance.sh`
6. Write the metadata file at `appliances/service/<yourappliance>.yaml`

`make <yourappliance>[version]`


---

⚠️ Important when **updating** an existing appliance (building another image with packer and updating its yaml metadata):

- update `version` value in the metadata, so that OpenNebula clients are forced to update their cached metadata
- update `creation_time`, to current epoch time
- image metadata (`size`, `checksums`) must also be current
