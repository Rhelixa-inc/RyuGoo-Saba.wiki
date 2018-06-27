Saba Master is a job handler that provides REST API endpoint and launches SabaWorker with ansible.

The start of the Saba Master itself is as follows:

```
docker-compose -f RyuGoo-Saba/SabaMaster/docker-compose.master.yml up -d --build
```

As the REST API endpoint, port 8080 is used. This part can be changed by setting `/SabaMaster/pySabaMaster/config.py`.

By accessing `localhost:8080/doc/` from the browser, you can check API docs and execute API using swagger UI.

## Implimentation
It manages 4 docker-container with docker-compose.

Each container is as follows:
- API Server
- redis
    - for key value store
- PostgreSQL
    - for job table
- Azure CLI and ansible
    - to launch SabaWorker

### API Server
As a framework of API server:
- `flask`
- `flask-restplus`

are used.

The reason for using flask-restplus is to get UI and documentations conforming to swagger.

## REST API Endpoint
Currently, REST API endpoint is provided as follows:
- `GET /admin/`
    - Confirm the existence of the server
- `POST /azure/`
    - Pass Azure credential information
- `POST /jobs/`
    - Register job and launch SabaWorker
- `GET /jobs/`
    - Acquire Job table
- `DELETE /jobs/{job_id}
    - Delete Job`
- `GET /jobs/{job_id}`
    - Get detailed information of job

## Job Table
