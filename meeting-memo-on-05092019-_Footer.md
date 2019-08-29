osrm project kick-off

Why OSRM
#1. OSRM provide API for all backend service, such as direction, tile, map matching
#2. Experience to enhance streaming map
 
Targets
#1. OSRM + HERE Traffic + OSM.  6/30 POC server.  Jay/ Yang Chen (around 6/30, 50%)
   - OSRM + Traffic solution (05/17) Jay, Perry, Lichen, Junwei
 
#2. OSRM + HERE data + HERE traffic (Perry) 6/30
    OSRM comoile NA HERE PBF
    (todo: EU/CN, merge code to telenav-master)
 
  - Validation OSRM + HERE + Traffic (Yang Chen)
  - Tile based graph implementation (Xizhen + Mingzhou)
    Graph API/Map Matching (Xufeng)
 
#3. OSRM deoployment with docker + K8S. （Jay）
  - Cantainer for NGX solution
  - OSRM
 
#4. evaluation vs ngx
 
 
Reference:
- http://project-osrm.org/docs/v5.5.1/api/#general-options
- https://github.com/Telenav/open-source-spec
 
 