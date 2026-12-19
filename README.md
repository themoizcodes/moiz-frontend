# moiz-frontend

Taskboard web app: static files served by Nginx, which also proxies `/api/` to the backend. The browser only ever talks to the frontend server.

## Run locally

Needs Docker and a running backend.

```bash
docker build --build-arg BACKEND_URL=http://host.docker.internal:5000 -t moiz-frontend .
docker run --rm -p 8080:80 --add-host host.docker.internal:host-gateway moiz-frontend
```

## Variables

| Name | Purpose |
|---|---|
| `BACKEND_URL` | Backend base URL, set as a build argument |

## Pipeline

A push to `main` runs the `Jenkinsfile`: lint, build with the DEV backend URL, deploy over SSH, check for HTTP 200. The infra pipeline must have run first.

Jenkins credential: `app-ssh-key`. Server IPs are looked up in AWS through the Jenkins instance role.
