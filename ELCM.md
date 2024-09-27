## Overview

**[ELCM](https://github.com/6G-SANDBOX/ELCM)** has been designed as a modular application, with the intention of making certain components easily replaceable or extended, while minimizing the effect of changes in other parts of the application. At the same time, there is an emphasis on re-usability, where several data structures and generic logic can be shared between the different components of the application.

You can find the documentation on [ELCM docs](https://github.com/6G-SANDBOX/ELCM/tree/main/docs).

## Download

The latest version of ELCM appliance can be downloaded from the OpenNebula public Marketplace. The appliance includes the [backend](https://github.com/6G-SANDBOX/ELCM) and the [frontend](https://github.com/6G-SANDBOX/portal) of the ELCM.

* [v3.6.3](https://marketplace.mobilesandbox.cloud:9443/appliance/elcm363)

## Components

| Component                 | Version   |
| ------------------------- | --------- |
| Ubuntu                    | 22.04 LTS |
| ELCM backend + frontend   | v3.6.3    |
| Contextualization package | 6.10.0    |

## Requirements

* OpenNebula version: >= 6.4
* Minimum RAM: 4GiB
* Minimum vCPU: 2
* Minimum storage: 7GiB

## Features and Usage

This appliance comes with ELCM backend and frontend installed, following [ELCM backend official install guide](https://github.com/6G-SANDBOX/ELCM/blob/main/docs/1_CONFIGURATION.md) and [ELCM frontend official install guide](https://github.com/6G-SANDBOX/portal?tab=readme-ov-file#installing-development) including the following features:

- Backend configuration file in ``/opt/ELCM/config.yml``
- Frontend configuration file in ``/opt/ELCM_FRONTEND/config.yml``

### Contextualization
The contextualization parameters ([CONTEXT section](https://docs.opennebula.io/stable/management_and_operations)) in the VM template controls the configuration of the service, see the table below:

| Parameter                            | Default        | Description                                      |
| ------------------------------------ | -------------- | ------------------------------------------------ |
| ``ONEAPP_ELCM_GRAFANA_PASSWORD``     | ``admin``      | Password used to login into the Grafana.         |
| ``ONEAPP_ELCM_INFLUXDB_DATABASE``    | ``elcmdb``     | Database name.                                   |
| ``ONEAPP_ELCM_INFLUXDB_PASSWORD``    | ``admin``      | Password used to login into the InfluxDB.        |
| ``ONEAPP_ELCM_INFLUXDB_USER``        | ``admin``      | Username used to login into the InfluxDB.        |