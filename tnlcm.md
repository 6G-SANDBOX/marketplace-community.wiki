## Overview
<p align="center">
  <a href="https://github.com/6G-SANDBOX/TNLCM"><img src="https://raw.githubusercontent.com/6G-SANDBOX/TNLCM/main/docs/static/TNLCM.png" width="300" title="TNLCM"></a>
</p>

**[TNLCM](https://github.com/6G-SANDBOX/TNLCM)** has been designed as a modular application, with the intention of making certain components easily replaceable or extended, while minimizing the effect of changes in other parts of the application. At the same time, there is an emphasis on re-usability, where several data structures and generic logic can be shared between the different components of the application.

You can find the documentation on [TNLCM docs](https://github.com/6G-SANDBOX/TNLCM/tree/main/docs).


## Download

The latest version of TNLCM appliance can be downloaded from the OpenNebula public Marketplace. The appliance includes the [backend](https://github.com/6G-SANDBOX/TNLCM) and the [frontend](https://github.com/6G-SANDBOX/TNLCM_FRONTEND) of the TNLCM.

* [v0.2.0](https://marketplace.mobilesandbox.cloud:9443/appliance/tnlcm020)
* [v0.1.0](https://marketplace.mobilesandbox.cloud:9443/appliance/tnlcm010)

## Components

| Component                 | Version   |
| ------------------------- | --------- |
| Ubuntu                    | 22.04 LTS |
| TNLCM backend + frontend  | v0.2.0    |
| Contextualization package | 6.10.0    |

## Requirements

* OpenNebula version: >= 6.4
* Minimum RAM: 4GiB
* Minimum vCPU: 2
* Minimum storage: 7GiB

## Features and Usage

This appliance comes with TNLCM backend and frontend installed, following [TNLCM backend official install guide](https://github.com/6G-SANDBOX/TNLCM?tab=readme-ov-file#rocket-getting-started-locally) and [TNLCM frontend official install guide](https://github.com/6G-SANDBOX/TNLCM_FRONTEND?tab=readme-ov-file#rocket-getting-started-locally) including the following features:

- Backend configuration file in ``/opt/TNLCM/.env``
- Frontend configuration file in ``/opt/TNLCM_FRONTEND/.env``

### Contextualization
The contextualization parameters ([CONTEXT section](https://docs.opennebula.io/stable/management_and_operations)) in the VM template controls the configuration of the service, see the table below:

| Parameter               | Default                                | Description                                                                          |
| ----------------------- | -------------------------------------- | ------------------------------------------------------------------------------------ |
| ``JENKINS_HOST``        | ``127.0.0.1``                          | IP address of the Jenkins server used to deploy the Trial Networks                   |
| ``JENKINS_JOB_DEPLOY``  | ``TN_DEPLOY``                          | Name of the Jenkins pipeline used to deploy Trial Networks                           |
| ``JENKINS_JOB_DESTROY`` | ``TN_DESTROY``                         | Name of the Jenkins pipeline used to destroy Trial Networks                          |
| ``JENKINS_PASSWORD``    | ``tnlcm``                              | Password used to login into the Jenkins server to access and retrieve pipeline info. |
| ``JENKINS_TOKEN``       | ``114803bbd81a27f5eb9052ce4d3b9212d4`` | Token to authenticate while sending POST requests to the Jenkins Server API          |
| ``JENKINS_USERNAME``    | ``tnlcm``                              | Username used to login into the Jenkins server to access and retrieve pipeline info. |
| ``ANSIBLE_VAULT``       |                                        | Password used to decrypt the contents of the 6G-Sandbox-Sites repository file        |

### TNLCM backend

To configure TNLCM backend use the parameter ``JENKINS_HOST``, ``JENKINS_JOB_DEPLOY``, ``JENKINS_JOB_DESTROY``, ``JENKINS_PASSWORD``, ``JENKINS_TOKEN``, ``JENKINS_USERNAME`` and ``ANSIBLE_VAULT``. All parameters are mandatory. If any of them are missing, TNLCM will throw an error.