# SabaCLI
SabaCLI is command line tools and provides the following subcommand:
- start
    - Start the SabaMaster VM
- stop 
    - Stop the  SabaMaster VM
- purge
    - Delete the SabaMaster VM
- log
    - Display log of SabaMaster
- job
    - Subcommand to handle jobs
- info
    - Confirm azure user credential imformation
- import
    - Import cluster connection configuration on other PC

## Install
Use git to fetch the source from GitHub and use docker-compose to create the CLI environment:

```
$ git clone https://github.com/Rhelixa-inc/RyuGoo-Saba.git
$ docker-compose -f ./RyuGoo-Saba/SabaCLI/docker-compose.CLI.yml up -d --build
$ docker-compose -f ./RyuGoo-Saba/SabaCLI/docker-compose.CLI.yml exec cli bash
$ saba
```

## Constitution
It manages one docker-container with docker-compose.

As contained in docker-container:
- `python3`
- `SabaCLI`
- `Ansible`
- `Azure CLI`

Use docker-compose to mount the following directory on host os:
- `config`
- `CWL_files`

These are mounted in `/RyuGoo-Saba/SabaCLI/` and are mounted to handle:
- azure user credential imformation
- cluster connection configuration
- cwl files submited as job 

## Details of each subcommand
### start
### stop
### purge
### log
### job
### info
### import