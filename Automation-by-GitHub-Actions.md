

## Behaviors
| Event | On | Changed Contents | Will Trigger | Result | Design Purpose |
| ----- | -- |---------------- | ------------ | ------ | -------------- |
| `push`| any branches | anything in [docker-orchestration/osrm-backend-dev](https://github.com/Telenav/osrm-backend/tree/master/docker-orchestration/osrm-backend-dev) folder | [Build Docker - osrm-backend-dev](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Build+Docker+-+osrm-backend-dev%22) | `telenavmap/osrm-backend-dev` | automatically build docker images for testing | 
| `push`| any branches |`C++/Go` codes/cmakes, `Lua` profiles, [docker-orchestration/osrm-backend](https://github.com/Telenav/osrm-backend/tree/master/docker-orchestration/osrm-backend) | [Build Docker - osrm-backend](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Build+Docker+-+osrm-backend%22) | `telenavmap/osrm-backend` | make sure codes compilable; automatically build docker images for testing |
| `push`| tags with `osrm-backend-dev/` prefix | N/A | [Release Docker - osrm-backend-dev](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+Docker+-+osrm-backend-dev%22) | `telenavmap/osrm-backend-dev` | `telenavmap/osrm-backend-dev` docker release |
| `push`| tags with `osrm-backend/` prefix | N/A | [Release Docker - osrm-backend](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+Docker+-+osrm-backend%22) | `telenavmap/osrm-backend` | `telenavmap/osrm-backend` docker release | 

## Docker Image Tags Rule
- For [Build Docker - osrm-backend-dev](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Build+Docker+-+osrm-backend-dev%22) and [Build Docker - osrm-backend](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Build+Docker+-+osrm-backend%22),     
  - `${BRANCH_NAME}-${GIT_SHA_FIRST_7}-${DATE}`: E.g., `telenavmap/osrm-backend-dev:action-osrm-backend-dev-f41a955-20200303`.
  - If it's triggered on `master`, the `latest` tag will also be updated.     
- For [Release Docker - osrm-backend-dev](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+Docker+-+osrm-backend-dev%22) and [Release Docker - osrm-backend](https://github.com/Telenav/osrm-backend/actions?query=workflow%3A%22Release+Docker+-+osrm-backend%22),     
  - `${GIT_TAG_WITHOUT_PREFIX}`: E.g., `osrm-backend-dev/v1.0` will generate `telenavmap/osrm-backend-dev:v1.0`.    
  - The `latest` tag will always be updated for releases.    

## Images on DockerHub
- [DockerHub - telenavmap/osrm-backend-dev](https://hub.docker.com/r/telenavmap/osrm-backend-dev)
- [DockerHub - telenavmap/osrm-backend](https://hub.docker.com/r/telenavmap/osrm-backend)    
