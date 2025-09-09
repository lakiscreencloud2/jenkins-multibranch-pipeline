# Jenkins Multibranch Pipeline with Docker-in-Docker

This project provides a ready-to-use, fully automated Jenkins setup using Docker. It leverages the **Configuration as Code (JCasC)** plugin to configure Jenkins on startup, including the creation of a multibranch pipeline job. The entire environment is orchestrated using Docker Compose, featuring a Jenkins controller and a Docker-in-Docker (DinD) service to allow Jenkins to build and run Docker-based agents.

-----

## Project Structure

This repository contains three key files that work together to create the Jenkins environment.

  * **`Dockerfile`**: This file defines a custom Jenkins image. It starts with the official Jenkins LTS image, installs the Docker command-line client, and then installs all necessary Jenkins plugins, such as `configuration-as-code`, `docker-workflow`, and `github-branch-source`. This ensures that when the container starts, Jenkins has all the tools and plugins it needs to function as specified in the configuration.

  * **`docker-compose.yml`**: This is the core orchestration file. It defines and links two main services: `jenkins` and `docker`.

      * The **`jenkins` service** builds the image from our custom `Dockerfile` and runs the Jenkins controller. It's configured to communicate with the `docker` service for all Docker operations.
      * The **`docker` service** runs a "Docker-in-Docker" container, which provides a dedicated and isolated Docker daemon for Jenkins to use. This setup prevents the need to mount the host's Docker socket, which is a more secure practice.
      * It also defines the necessary **volumes** for persisting Jenkins data (`jenkins_home`) and sharing Docker TLS certificates (`jenkins-docker-certs`).

  * **`jenkins.yaml`**: This is the configuration file for the JCasC plugin. It contains all the setup instructions that are automatically applied when Jenkins starts. This file is responsible for creating an admin user, setting the security configuration, and using the **Job DSL** plugin to define and create the multibranch pipeline job that points to an external Git repository.

-----

## How to Run

1.  Make sure you have Docker and Docker Compose installed on your machine.
2.  Clone this repository.
3.  Open a terminal in the project's root directory.
4.  Run the command: `docker-compose up -d`
5.  Open your web browser and navigate to `http://localhost:8080`.
6.  Log in with the credentials `admin` / `admin`. The multibranch pipeline job "Starter Android App" will be pre-configured and ready.

-----

## Important Details

This section dives deeper into specific configuration choices and explains the reasoning behind them.

### Why is `jenkins_home` mounted to the DinD container?

The `jenkins_home` volume is mounted into the `docker` (DinD) container to give the Docker daemon access to the Jenkins workspace.

```yaml
# In docker-compose.yml
services:
  docker:
    # ...
    volumes:
      - jenkins-docker-certs:/certs/client
      - jenkins_home:/var/jenkins_home # This line is crucial
```

Here’s the breakdown of why this is necessary:

1.  **Who Runs What**: Your Jenkins controller runs in the `jenkins` container. When a pipeline needs a Docker-based agent, the controller (acting as a Docker client) sends a `docker run` command to the Docker daemon running in the `dind` container.
2.  **Workspace Mounting**: This `docker run` command includes an instruction to mount the pipeline's workspace from the controller into the new agent container. For example: `-v /var/jenkins_home/workspace/my-job:/home/jenkins/agent/workspace`.
3.  **The Path Problem**: The Docker daemon inside the `dind` container executes this command. If the `dind` container does not have `/var/jenkins_home` mounted, it has no idea where to find that path. The path `/var/jenkins_home/workspace/my-job` exists in the `jenkins` container, but not in the `dind` container.
4.  **The Solution**: By mounting the **same `jenkins_home` volume** to `/var/jenkins_home` in both the `jenkins` and `dind` containers, you ensure the Docker daemon can find the source directory for the workspace mount. When the daemon receives the instruction to mount `/var/jenkins_home/workspace/...`, it can now locate it within its own filesystem and successfully create the agent container.

Without this line, the Docker daemon can't fulfill the volume mount request, causing the agent container to fail to start correctly. The Jenkins pipeline then hangs, waiting for an agent that will never connect.

### The Role of TLS Certificates (`jenkins-docker-certs`)

The communication between the Jenkins controller (client) and the DinD container (Docker daemon server) is secured with TLS. The `jenkins-docker-certs` volume is essential for sharing the required certificates.

  * **How it Works**: The `docker:dind` image is designed to automatically generate TLS certificates on startup to secure its API endpoint. It places these certificates in the directory specified by the `DOCKER_TLS_CERTDIR` environment variable, which is `/certs` in our case.
  * **Sharing is Caring**: The `docker-compose.yml` mounts the named volume `jenkins-docker-certs` to `/certs/client` inside the `dind` container. The DinD startup script places the client certificates and the Certificate Authority (CA) in this shared volume.
  * **Client Configuration**: The same volume is then mounted (as read-only) into the `jenkins` container at `/certs/client`. The following environment variables tell the Jenkins Docker client how to use them:
      * `DOCKER_HOST=tcp://docker:2376`: Points to the secure TCP endpoint of the DinD service.
      * `DOCKER_TLS_VERIFY=1`: Enforces TLS, telling the client to verify the server's identity.
      * `DOCKER_CERT_PATH=/certs/client`: Tells the client where to find the CA to verify the server and the client certs for authentication.

In short, this setup creates a secure, authenticated channel between Jenkins and its Docker daemon, ensuring that only our Jenkins instance can issue commands to it.

### Automated Setup via JCasC

The entire Jenkins configuration is automated, bypassing the interactive initial setup wizard. This is achieved through two key settings in `docker-compose.yml`.

1.  **Bypassing the Setup Wizard**: The setup wizard is disabled by passing a Java system property to Jenkins on startup.

    ```yaml
    # In docker-compose.yml
    environment:
      - JAVA_OPTS=-Djenkins.install.runSetupWizard=false
    ```

    This flag tells Jenkins to skip the initial screen asking for an administrator password and plugin installation.

2.  **Configuration as Code (JCasC)**: The JCasC plugin automatically configures the instance based on a YAML file.

    ```yaml
    # In docker-compose.yml
    environment:
      # ...
      - CASC_JENKINS_CONFIG=/var/jenkins_config/jenkins.yaml
    volumes:
      - ./jenkins.yaml:/var/jenkins_config/jenkins.yaml:ro
    ```

    On startup, the JCasC plugin checks for the `CASC_JENKINS_CONFIG` environment variable. We set this variable to point to a path inside the container and then mount our local `jenkins.yaml` file to that exact path. Jenkins reads this file and applies all specified configurations—creating users, setting up security, and running the Job DSL script to create the multibranch pipeline—resulting in a fully configured, ready-to-use instance from the moment it starts.
