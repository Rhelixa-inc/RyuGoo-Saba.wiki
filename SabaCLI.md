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
    - Confirm azure user credencial imformation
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
