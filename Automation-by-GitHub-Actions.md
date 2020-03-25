
# Automation
## CI 
Automatically trigger build and test for `push` and `pull_request`.     

| Action | Description | 
| - | - |
|[osrm-backend CI](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22osrm-backend+CI%22) |`cpp` build on both `linux` and `macosx`, will have unittests later. | 
|[Go CI](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Go+CI%22)|`Go` build and test check. |      

## Build Docker
Automatically build and publish docker image if anything changed on any branch.     
Refer to [Docker Image Tags Rule](#docker-image-tags-rule) and [Images on DockerHub](#images-on-dockerhub) to find your images.      

| Action | Description | 
| - | - |
|[Build Docker - osrm-backend-dev](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Build+Docker+-+osrm-backend-dev%22) | Build and publish `telenavmap/osrm-backend-dev` docker image if anything changed on any branch.|     
|[Build Docker - osrm-backend](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Build+Docker+-+osrm-backend%22)|Build and publish `telenavmap/osrm-backend` docker image if anything changed on any branch.|     

## Release
Automatically build and release docker images/binaries when create new release on [GitHub Release](https://github.com/Telenav/osrm-backend/releases) page.    

| Action | Description | 
| - | - |
|[Release Docker - osrm-backend-dev](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+Docker+-+osrm-backend-dev%22) | Release `telenavmap/osrm-backend-dev` docker only if tag created with `osrm-backend-dev/` prefix.  <br> Refer to [Docker Image Tags Rule](#docker-image-tags-rule) and [Images on DockerHub](#images-on-dockerhub) to find the released images. | 
|[Release Docker - osrm-backend](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+Docker+-+osrm-backend%22) | Release `telenavmap/osrm-backend` docker only if tag created with `osrm-backend/` prefix.   <br> Refer to [Docker Image Tags Rule](#docker-image-tags-rule) and [Images on DockerHub](#images-on-dockerhub) to find the released images. | 
|- [Release cmd/osrm-files-extractor](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+cmd%2Fosrm-files-extractor%22) <br>- [Release cmd/trafficproxy-cli](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+cmd%2Ftrafficproxy-cli%22) <br>- [Release cmd/oasis](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+cmd%2Foasis%22) | Release widely use binaries then people can easy to get.  <br> Find the released binaries on [GitHub Release Assets](https://github.com/Telenav/osrm-backend/releases). | 



# Docker Image Tags Rule
- For [Build Docker - osrm-backend-dev](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Build+Docker+-+osrm-backend-dev%22) and [Build Docker - osrm-backend](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Build+Docker+-+osrm-backend%22),     
  - `${BRANCH_BASENAME}-${GIT_SHA_FIRST_7}-${DATE}`: E.g., `telenavmap/osrm-backend-dev:action-osrm-backend-dev-f41a955-20200303`.
  - If it's triggered on `master`, the `latest` tag will also be updated.     
- For [Release Docker - osrm-backend-dev](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+Docker+-+osrm-backend-dev%22) and [Release Docker - osrm-backend](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+Docker+-+osrm-backend%22),     
  - `${GIT_TAG_BASENAME}`: E.g., `osrm-backend-dev/v1.0` will generate `telenavmap/osrm-backend-dev:v1.0`.    
  - The `latest` tag will always be updated for releases.    

# Images on DockerHub
- [DockerHub - telenavmap/osrm-backend-dev](https://hub.docker.com/r/telenavmap/osrm-backend-dev)
- [DockerHub - telenavmap/osrm-backend](https://hub.docker.com/r/telenavmap/osrm-backend)    
