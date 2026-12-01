# Docker Reference Information

## What are Docker containers?
- Docker containers are a way to package applications with all the dependencies and configurations in the form of a portable artefact to make development and deployment easier.
- Containers live in container repositories that serve as a storage place for containers.
- Companies have private repositories.
- Public repositories for Docker are stored in DockerHub.

## Advantage of conatainers

### Application Development

- **Before containers**, each developer was expected to install all of the dependency binaries on their systems.
- Different OS requires different installation steps and files.
- This tends to be tedious, with a higher chance of errors when several steps are involved.
- More complex applications also require a longer time for setup.
- **Containers** don't require the user to install dependencies on its own OS as it has its own isolated environment.
- It is packaged with all needed configuration.
- One command is enough to install the app irrespective of the OS.

### Application Deployment

- **Before containers**: Developer's machine → Transfer code → Configure environment on server → Install dependencies manually → Run application → Environment conflicts / deployment issues
- **After containers**: Developer's machine → Package application + dependencies into container → Build container image → Deploy image to server → Run container → Consistent application environment

  ## Containers through a Technical Lens
  - Containers are layers of imahes with a Base image at the bottom and an Application Image at the top.
  - The Base Image is generally a Linux Base Image, Alpine as it is small in size.
