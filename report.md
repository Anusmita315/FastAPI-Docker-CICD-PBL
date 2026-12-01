# FastAPI Student API with Docker and CI/CD

## 1. Aim

To package a FastAPI Student API with Docker and Docker Compose, define automated checks for its API routes, and configure a GitHub Actions workflow to run those checks before building and pushing a Docker image to Docker Hub.

## 2. Objectives

- Inspect and document the FastAPI application and its routes.
- Define a Docker image that installs the Python dependencies and starts the API.
- Configure Docker Compose to build and run the API with a host-to-container port mapping.
- Use `automationTesting.py` to send requests to the API routes and check their HTTP responses.
- Configure GitHub Actions to start the API, run the automated checks, build the image, and attempt publication to Docker Hub.
- Keep the PBL implementation in its dedicated repository and link to it from the main coursework repository.

## 3. Problem Statement

A backend API should be straightforward to run in a consistent environment and should be checked automatically when code changes are pushed. Without container configuration, developers must set up the runtime and dependencies themselves. Without automated API checks, route regressions may go unnoticed. This project applies Docker, Docker Compose, a Python route-checking script, and GitHub Actions to a small FastAPI Student API. The repository configuration shows the intended build and publishing process; a successful Docker Hub publication requires valid repository secrets and a successful workflow run.

## 4. Technologies Used

| Technology | Use in this project |
|---|---|
| Python | Implements the API and the route-checking script. |
| FastAPI | Defines the HTTP endpoints in `main.py`. |
| Uvicorn | Runs the ASGI application locally, in the container, and in GitHub Actions. |
| Docker | Builds an image from the `Dockerfile`. |
| Docker Compose | Builds and starts the `fastapi` service and maps port 8000. |
| GitHub Actions | Checks out the repository, installs dependencies, starts the app, runs tests, and runs Docker commands on pushes to `main`. |
| Docker Hub | The workflow is configured to log in and push a version-tagged image. |
| `urllib.request` and `json` | Standard-library modules used by `automationTesting.py` to make requests and parse JSON. |

The Python dependencies declared in `requirements.txt` are `fastapi` and `uvicorn`. No version pins are specified in that file.

## 5. Existing FastAPI Student API Project

The existing application used for this PBL is the FastAPI Student API implemented in `main.py`. It exposes general status endpoints and returns a small in-memory list of student records. The records shown in the source are Aarav and Diya, each with an ID and a course value. The source does not implement database persistence or student create, update, or delete operations.

## 6. Project Overview

The API is created with `FastAPI(title="Student API - FastAPI")`. A request middleware measures request duration and logs the HTTP method, path, response status, and duration. If an exception escapes request processing, the middleware logs the exception and a 500 status before re-raising it. The application provides a root information route, a health route, and a route that returns the student list.

Student records are stored in a Python list in process memory. They are sample data and are not backed by a database.

## 7. Project Architecture

```text
HTTP client / automationTesting.py
                │
                ▼
        FastAPI application
        ├── request logging middleware
        ├── GET /          application information
        ├── GET /health    health status
        └── GET /students  in-memory student list
                │
                ▼
       Uvicorn ASGI server
         (port 8000)
```

For container execution, Docker starts Uvicorn inside the image. Docker Compose maps host port 8000 to container port 8000. The GitHub Actions workflow starts Uvicorn directly on the runner for the API checks, then invokes Docker build and push commands.

## 8. Project Structure

```text
FastAPI-Docker-CICD-PBL/
├── .github/
│   └── workflows/
│       └── ActionsYaml.yaml
├── .gitignore
├── Dockerfile
├── automationTesting.py
├── docker-compose.yml
├── main.py
└── requirements.txt
```

The `report.md` file is the report in this repository. `.gitignore` excludes `.env`, Python bytecode/cache files, and `.venv`.

## 9. API Routes

The route definitions in `main.py` are:

| Method | Route | Behavior in the source |
|---|---|---|
| GET | `/` | Returns JSON identifying the application as Student API, the framework as FastAPI, and status as `running`. |
| GET | `/health` | Returns JSON with status `healthy`. |
| GET | `/students` | Returns the in-memory list of two student dictionaries, each containing `id`, `name`, and `course`. |

No other API routes are defined in the inspected `main.py`.

## 10. Dockerfile

The `Dockerfile` uses `python:3.12-slim` as its base image, sets `/app` as the working directory, copies `requirements.txt`, and installs the declared dependencies with pip. It then copies the project files into the image, declares port 8000, and starts the app with Uvicorn bound to `0.0.0.0:8000`.

The container command is equivalent to:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

## 11. Docker Containerization

The application is configured to run in a Docker container. The Dockerfile packages the Python runtime, dependencies, source files, and Uvicorn startup command into an image. The workflow invokes `docker build` with the tag `${{ secrets.DOCKERUSERNAME }}/fastapi-app:v0.1`.

The repository contains the build configuration and workflow command. The checked-in files alone do not establish that an image build or container run has succeeded in a particular environment.

## 12. Docker Compose

`docker-compose.yml` defines one service:

| Service | Configuration |
|---|---|
| `fastapi` | Builds from the current directory using `build: .`, names the container `fastapi-app`, and maps host port 8000 to container port 8000. |

The file does not define additional services, volumes, environment variables, or health checks. A local run can be started with `docker compose up --build` from the project directory; this command is a usage instruction, not a recorded execution result.

## 13. `automationTesting.py`

The script sets `BASE_URL` to `http://127.0.0.1:8000` and defines `test_route(path, expected_status=200)`. For each path, the function sends a request with `urllib.request.urlopen` and a five-second timeout. It reads and prints the response, compares the returned status with the expected status, and parses the response body as JSON. If an exception occurs, the script prints a failure message and re-raises the exception, causing the process to fail.

When run as a script, it calls the check for `/`, `/health`, and `/students`, then prints a success message if those calls complete without raising an exception.

## 14. Automated API Testing

The test script contains checks for all three routes declared in `main.py`. Each call uses the default expected status of 200 and verifies that the response body can be parsed as JSON. The checks do not compare specific JSON fields or student values, and do not cover invalid paths or non-200 responses.

The workflow starts Uvicorn, waits five seconds, and runs `python automationTesting.py`. The repository contains this test procedure but no captured test log or run result. Therefore, this report describes the configured checks without claiming a verified pass result.

## 15. GitHub Actions Workflow

The workflow file is `.github/workflows/ActionsYaml.yaml`, named `FastAPI CI/CD`. It is configured to run on pushes to the `main` branch and defines one Ubuntu job named `test-and-build`.

The job steps, in configured order, are:

1. Check out the repository using `actions/checkout@v4`.
2. Set up Python 3.12 using `actions/setup-python@v5`.
3. Install dependencies from `requirements.txt`.
4. Start Uvicorn on port 8000 in the background and wait five seconds.
5. Run `python automationTesting.py`.
6. Log in to Docker Hub using the `DOCKERUSERNAME` and `DOCKERTOKEN` GitHub secrets.
7. Build an image tagged `${{ secrets.DOCKERUSERNAME }}/fastapi-app:v0.1`.
8. Push that image tag to Docker Hub.

The workflow configuration is present. A successful run depends on the Docker Hub secrets being configured correctly and on all preceding steps succeeding. No workflow execution record or push result is included in the inspected repository files.

## 16. CI/CD Process

The configured pipeline follows this sequence:

```text
FastAPI Application
        → Git Push to main
        → GitHub Actions starts on Ubuntu
        → Install Python dependencies and start Uvicorn
        → Automated API Tests
        → Docker Hub login using repository secrets
        → Docker Build
        → Docker Hub Push
```

This order ensures the configured API checks run before the Docker image build and push steps. If an earlier workflow step fails, GitHub Actions does not proceed normally to later steps. The source proves that these steps are configured, but not that a particular run completed successfully.

## 17. Docker Hub Integration

The workflow contains commands to authenticate to Docker Hub using the GitHub secrets `DOCKERUSERNAME` and `DOCKERTOKEN`. It builds and pushes the version tag `fastapi-app:v0.1` under the configured Docker Hub username.

The secret names and commands are present in the workflow. Secret values are not stored in the source files, and the repository does not include evidence of a successful authentication or image push. Docker Hub publication is therefore configured but its success is not verified by the inspected repository contents.

## 18. Connection with `Backend-Development-New`

This PBL is maintained in the dedicated repository [Anusmita315/FastAPI-Docker-CICD-PBL](https://github.com/Anusmita315/FastAPI-Docker-CICD-PBL). The local checkout's Git remote points to that repository.

The main coursework repository is [Anusmita315/Backend-Development-New](https://github.com/Anusmita315/Backend-Development-New). Its tracked file `BackendDevelopment/PBL/FastAPI-Docker-CICD-PBL.md` describes the PBL and links to the dedicated repository. The implementation remains in the separate PBL repository; it is not moved into the coursework repository.

## 19. Implementation / Working

The local application can be run by installing the dependencies and starting Uvicorn with `main:app` on port 8000. The Dockerfile contains the equivalent container startup command, and Docker Compose builds the image and publishes container port 8000 on host port 8000.

For automated checking, the API must be listening at the script's configured base URL. The test script requests each defined route, expects HTTP 200, and parses each body as JSON. In GitHub Actions, the workflow starts the API process before invoking the script. After the test step, the workflow logs in to Docker Hub, builds the image, and attempts to push it.

## 20. Results

The repository provides implementation/configuration for:

- A FastAPI Student API with three GET routes and request logging middleware.
- A Python script that requests and checks all three declared routes.
- A Dockerfile and Compose service for port 8000.
- A GitHub Actions workflow configured to run on pushes to `main`, run the API checks, build a tagged Docker image, and push that tag to Docker Hub.
- A link from the main coursework repository to the dedicated PBL repository.

No test execution output, successful GitHub Actions run, or Docker Hub image publication evidence was found in the inspected files. Those outcomes are not claimed as verified results.

## 21. Learning Outcomes

This project demonstrates the practical configuration of a FastAPI service, middleware-based request logging, route-level HTTP checks using Python's standard library, dependency installation in a Python container, port mapping through Compose, and a CI/CD workflow that sequences tests before image publication. It also demonstrates how to keep an implementation repository separate while linking it from a coursework repository.

## 22. Challenges and Troubleshooting

- **The API must be running for the script to connect.** `automationTesting.py` targets `127.0.0.1:8000`; the workflow starts Uvicorn and includes a five-second delay before running it.
- **Docker Hub credentials must be available to the workflow.** The workflow references `DOCKERUSERNAME` and `DOCKERTOKEN`. Missing or invalid secrets would prevent authentication and the subsequent push.
- **The workflow trigger is limited to pushes to `main`.** Pushes to other branches are not covered by the trigger shown in the file.
- **The route checks validate status and JSON syntax, not response contents.** They do not assert particular fields or values, so stronger contract checks would require additional assertions.
- **The student data is in memory.** It is sample data and is not persisted between application processes.
- **Execution evidence is separate from configuration.** The checked-in files define test and publishing commands, while actual pass/fail and publication outcomes require workflow run records or other execution evidence.

## 23. Conclusion

The dedicated FastAPI PBL repository contains the student API, Dockerfile, Docker Compose configuration, route-testing script, and a GitHub Actions workflow configured to run tests before building and pushing a Docker image. The main `Backend-Development-New` coursework repository links to this separate PBL repository. The repository supports reporting these features as implemented in code and configuration. It does not, by itself, establish that automated tests passed, that a GitHub Actions run succeeded, or that an image was published to Docker Hub; those results remain unverified.

## 24. References

1. PBL source repository: [FastAPI-Docker-CICD-PBL](https://github.com/Anusmita315/FastAPI-Docker-CICD-PBL).
2. Main coursework repository: [Backend-Development-New](https://github.com/Anusmita315/Backend-Development-New).
3. `main.py` — application metadata, middleware, student data, and API routes.
4. `Dockerfile` — Python base image, dependency installation, exposed port, and application command.
5. `docker-compose.yml` — Compose service and port mapping.
6. `automationTesting.py` — HTTP route checks and JSON parsing.
7. `.github/workflows/ActionsYaml.yaml` — push trigger, test job, Docker Hub login, image build, and push commands.
8. `requirements.txt` — FastAPI and Uvicorn dependencies.
9. `.gitignore` — ignored local configuration and Python-generated files.
