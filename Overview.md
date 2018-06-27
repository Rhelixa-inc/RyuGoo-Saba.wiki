# Overview
RyuGoo-Saba is an execution engine aimed at running Common Workflow Language (CWL) on cloud computing. The differences from the other cloud enabled CWL runners like Toil and Cromwell is aimed at building a cluster environment including the launch of VM just by user inputting user information of each cloud vendor.

In the present situation, it correspond only to Azure, Alpha version.

## System configuration diagram
![System configuration diagram](https://i.imgur.com/tLk9aY8.png)

RyuGoo-Saba is divided into three components.

- Saba-CLI
    - Command Line Tool
- Saba-Master
    - Job  Handler
- Saba-Worker
    - Job Executer

Each component is all running on docker-compose. Communication with the REST API endpoint is encrypted by the SSL / TLS protocol.

### SabaCLI
- Command line tools running on docker-compose
- Receives Azure user credencial information, launch SabaMaster on cloud computing
- Uses SabaMaster's Rest API to provide commands to users

### SabaMaster
- Provides REST API endpoint
- Receives CWL job from SabaCLI, starts VM as SabaWorker on cloud computing
- Manages Job status, log of Job, URLs of result files, etc.
- When CWL job finishes, deletes the SabaWorker VM

### SabaWorker
- Manages input data and output data using network storage
- Executes CWL job using [cwltool](https://github.com/common-workflow-language/cwltool)