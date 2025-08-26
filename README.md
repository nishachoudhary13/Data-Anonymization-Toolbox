# Data Anonymization Project

## Overview

This project implements various data anonymization techniques, ranging from differential privacy to synthetic data generation. The goal is to provide a comprehensive set of tools for anonymizing sensitive datasets while preserving data utility. 

It supports methods such as grouping based mechanisms like k-anonymity, l-diversity, t-closeness, and differential privacy mechanisms like Laplace, Gaussian, and exponential noise addition. Synthetic data generation is also provided through models like CTGAN, Gaussian, and TVAE, ensuring flexibility in data anonymization approaches.

This project is a full-stack application consisting of a **React-based frontend** and a **Python-based backend** implemented as multiple modules. Each backend module is containerized using Docker, and the application is deployed using Docker Compose. The **frontend communicates with the backend** by making POST API requests to the various backend modules, which are running in Docker containers at different ports on the local host.

The deployment pipeline is automated using **GitHub Actions** to build and push new or updated Docker images of implementation to **GitHub Container Registry (GHCR)**.

## Project Structure

- **Frontend**: Provides a user interface for interacting with the anonymization modules, located under `data-anonymization-ui`.This is a React application, it also has a Dockerfile for containerization.
- **Backend**: Implements anonymization techniques in Python, organized under `data-anonymization-modules-implementation`. Each module has a Dockerfile for containerization.
- **Docker Compose**: Used to pull Docker images from GitHub Container Registry and deploy the backend services locally at various ports.
- **GitHub Workflow**: Automates the build and push of Docker images to GitHub Container Registry.

### `data-anonymization-modules-implementation`
This directory contains implementations of various anonymization techniques. Each folder represents a specific technique or module, and contains subdirectories for code:

- `ctgan-synthesis`: Synthetic data generation using CTGAN.
- `dp-exponential`: Differential privacy with the exponential mechanism.
- `dp-gaussian`: Differential privacy with the Gaussian mechanism.
- `dp-laplace`: Differential privacy with the Laplace mechanism.
- `dp-queries-ep`: Differential privacy with exponential mechanism applied to queries.
- `dp-queries-lp`: Differential privacy with Laplace mechanism applied to queries.
- `gaussian-copula`: Synthetic data generation using Gaussian copula.
- `k-anonymity`: Anonymization via k-anonymity.
- `l-diversity`: Anonymization via l-diversity.
- `t-closeness`: Anonymization via t-closeness.
- `tvae-synthesis`: Synthetic data generation using TVAE.

### `data-anonymization-ui`
This directory contains the user interface for interacting with the anonymization modules.

### GitHub Workflow

The project uses a GitHub Actions workflow to build and push Docker images for each backend module to GHCR automatically. This process is triggered by any changes pushed to the repository.

#### Workflow Steps

1. **Build Docker Images**: Builds the Docker images for each Python module.
2. **Push to GHCR**: Pushes the images to the GitHub Container Registry.

The workflow is defined in `/data-anonymization-modules-implementation/.github/workflows/docker-publish.yml`.

### Docker Compose

The project uses Docker Compose to manage and deploy multiple backend services locally. Each backend module is containerized, and Docker Compose pulls the images from the **GitHub Container Registry (GHCR)** and runs the containers on specified ports.

#### Key Features

1. **Pulls Docker Images**: Downloads the backend module images from GHCR.
2. **Service Management**: Deploys and manages multiple containers locally at different ports.
3. **Port Mapping**: Each container is accessible via a unique port as defined in the `docker-compose.yml`.

The configuration for these services is defined in `docker-compose.yml`.

### nginx

This folder contains an **Nginx configuration file** (`default.conf`) that acts as a reverse proxy for various backend services. The Nginx server listens on port `80` and forwards incoming requests to different backend services based on the request's URL path. Each backend service runs on a different port, and Nginx manages the routing of these requests.

#### Configuration Details

Each `location` block within `default.conf` is configured with the following settings:

- **proxy_pass**: Specifies the target service's URL and port.
- **proxy_set_header**: Passes additional headers for the request, including:
  - `Host`: The original host from the client.
  - `X-Real-IP`: The IP address of the client.
  - `X-Forwarded-For`: The client's original IP address for proxy chaining.
  - `X-Forwarded-Proto`: The protocol used by the client (HTTP/HTTPS).

### Structure

This repository includes a configuration file named `structure.json`, which defines various data processing techniques and their parameters. The structure is organized into categories, detailing different methods for data anonymization, differential privacy, and synthetic data generation.

#### Parameter Definitions

Each technique includes parameters that are described in the following format:

- **paramX**: Each parameter is defined with:
  - **label**: A description of the parameter.
  - **optional**: A boolean indicating whether the parameter is optional or required.

### Module Configuration

This repository includes a configuration file named `moduleConfig.json`, which defines the endpoints for various data processing modules. Each key corresponds to a specific technique, and the associated value is the URL where the module can be accessed locally.


## Prerequisites

To run this application, the following setup/installation must be present on the host machine:

1. **Docker**: Ensure Docker is installed to run containers.
2. **Personal Access Tokens**

## Setup Instructions

The application requires two GitHub Personal Access Tokens for various operations:

GHCR Token: This token is required to authenticate with GitHub Container Registry and pull images using Docker Compose.

Permissions: read:packages, write:packages, delete:packages, repo
GitHub API Token: This token is used by the frontend to create files or make other API calls to the GitHub repository.

Permissions: repo, workflow, contents
To set up these tokens:

Create the tokens in your GitHub account from the Developer Settings.
Export the tokens as environment variables on your machine:

```bash
export GHCR_TOKEN=<your_ghcr_token>
export GITHUB_API_TOKEN=<your_github_api_token>
```

## Add New Module

To define a new module, you need to create the following four files:

1. **module-name.py**: This file contains the implementation code in Python for your module.
2. **module-name.json**: This file holds metadata regarding the module, such as its description and parameters.
3. **Dockerfile**: This file is used for containerizing your module, ensuring it runs in a consistent environment.
4. **requirements.txt**: This file lists the dependencies required for your implementation code, which will be installed into the container.

### Updating Configuration Files

#### Update `structure.json`

Add your new module to the appropriate hierarchy level in the `structure.json` file. Include all the input parameters of the API in the following example format (Update appropriate names suitable for your module):

```json
"Data Synthesis": {
    "Synthetic Data Generation": {
        "CTGAN Synthesis": {
            "param1": {
                "label": "Columns to be anonymized",
                "optional": false
            },
            "param2": {
                "label": "Direct Identifier Columns",
                "optional": true
            }
        }
    }
}
```

#### Update moduleConfig.json
Add an entry for your module by defining the port. For example:
```json
"CTGAN Synthesis": "http://127.0.0.1:5005/ct-gan"
```

#### Update docker-compose.yml
Add your module under the services section following this example:
```yaml
ctgan-synthesis:
    image: ghcr.io/data-anonymization-tool/ctgan-synthesis:latest
    pull_policy: always
    ports:
      - "5005:5005"
    environment:
      - FLASK_ENV=development
      - FLASK_APP=ctgan-synthesis.py
      - FLASK_RUN_HOST=0.0.0.0
      - FLASK_RUN_PORT=5005
    volumes:
      - ./ctgan-synthesis:/app
    networks:
      - data-anonymization-tool-network
```

#### Update GitHub Workflow
In .github/workflows/docker-publish.yml, add your module name to the appropriate section for modules.

### Running the Application
After completing the above steps, you can run the application, and you will see your new module included.

All of the above steps can also be facilitated through the UI under the Add New Module section in the Code Editor Page.


## Running the Project

1. **Setup Containers**:
   - Login to docker using
     ```bash
     echo <Personal-Access-Token> | docker login ghcr.io -u data-anonymization-tool --password-stdin 
     ```
   - Deploy all modules on your local server using
   ```bash
     docker compose up
     ``` 

2. **Access Application**
    - To access frontend, open your browser and type http://localhost:3000

## Usage

From the UI, select the anonymization technique you want to use. Import your dataset using the provided option, click on "Run Anonymization," and get your anonymized data exported directly to your file system.

## Troubleshooting

1. **Docker Compose Fails to Pull Images**: Ensure your `GHCR_TOKEN` is correctly set and that you are logged into `ghcr.io`.
2. **API Calls Failing**: Ensure that the backend containers are running and accessible on the expected ports. Check the `docker-compose.yml` file for port configurations.

