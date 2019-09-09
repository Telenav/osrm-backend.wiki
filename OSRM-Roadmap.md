- OSRM Roadmap
   - [Current](#current)
   - [Future](#future)
   - [Past](#past)
   - [Backlog](#backlog)
   - [Meeting memo](#Meeting-Memo)

## Current
- [19Q2 ~ ] Evaluate OSRM's route quality & performance(To be grooming)
- [19Q3 ~ ] Integrate OSRM's route & table in Telenav production(DirectionAdapter)
- [19Q3 ~ ] Optimize OSRM with Telenav PBF(attributes compatiblity, data analysis) 
- [19Q3 ~ 19Q4] Optimize OSRM live traffic update.  More info: [problem description](https://github.com/Telenav/osrm-backend/issues/30#issuecomment-513318026), [project dashboard](https://github.com/Telenav/osrm-backend/projects/3), [user story mapping](https://github.com/Telenav/osrm-backend/issues/30#issuecomment-517485200)
- [19Q2 ~ 19Q4] Use container(etc: docker) and orchestration tool(etc: kubernetes) to automatic deploy OSRM solution(Including binary, data, live traffic solution), [deployment pipeline](https://github.com/Telenav/osrm-backend/blob/master-telenav/docs/design/osrm-with-telenav-traffic.md#release-and-deployment-pipeline)

## Future
- [19Q4 ~ ] Provide direction/matching/tile service for Telenav besides table service
- [20Q1 ~ ] Enable historic speed for OSRM([Project dashboard](https://github.com/Telenav/osrm-backend/projects/4))

## Past
- [19Q2 ~ 19Q3] Enable live traffic with OSRM, more info: [project dashboard](https://github.com/Telenav/osrm-backend/projects/2), [Design page](https://github.com/Telenav/osrm-backend/blob/master-telenav/docs/design/osrm-with-telenav-traffic.md), [OSRM Traffic Updater](https://github.com/Telenav/osrm-backend/tree/master-telenav/traffic_updater)
- [19Q1 ~ 19Q2] Enable OSRM based on professional data, more info: [project dashboard](https://github.com/Telenav/osrm-backend/projects/1) 
- [18Q4 ~ 19Q1] Enable table service for Telenav's internal team 
- [18Q4 ~ 19Q1] Research on important functionality in Vahalla([main page](https://github.com/Telenav/open-source-spec/tree/master/valhalla)).  Research on important features like: [Tile format](https://github.com/Telenav/open-source-spec/blob/master/valhalla/doc/valhalla-tile-general.md), [routing algorithm](https://github.com/Telenav/open-source-spec/blob/master/valhalla/doc/valhalla-routing.md), [matching service](https://github.com/Telenav/open-source-spec/blob/master/valhalla/doc/valhalla-mapmatching.md), etc
- [18Q3 ~ 19Q2] Research on important functionality in OSRM([main page](https://github.com/Telenav/open-source-spec/tree/master/osrm), [discussions](https://github.com/Telenav/open-source-spec/blob/master/routing_basic/resource/presentations/20190410_open_source_solution_for_Navigation.pptx)).  Research on important features like: [graph representation](https://github.com/Telenav/open-source-spec/blob/master/osrm/doc/understanding_osrm_graph_representation.md), [routing algorithm](https://github.com/Telenav/open-source-spec/blob/master/osrm/doc/bidirectional_dijkstra_in_osrm.md), [graph partition](https://github.com/Telenav/open-source-spec/blob/master/osrm/doc/osrm_partition.md), [customization](https://github.com/Telenav/open-source-spec/blob/master/osrm/doc/osrm_customization.md), [traffic update](https://github.com/Telenav/open-source-spec/blob/master/osrm/doc/osrm_traffic_update.md), [cost model](https://github.com/Telenav/open-source-spec/blob/master/osrm/doc/how_osrm_calculate_weight_and_duration.md), etc 
- [18Q2 ~ 18Q3] Evaluate popular open source routing engine: [OSRM](https://github.com/Project-OSRM/osrm-backend), [Vahalla](https://github.com/valhalla), [Graphhooper](https://github.com/graphhopper/graphhopper), etc.  [Comparison Report](https://github.com/Telenav/open-source-spec/blob/master/osrm/doc/osrm-vs-valhalla.md)
- [18Q1 ~ 18Q3] Research on latest routing strategy used in production.
         CRP([article](https://github.com/Telenav/open-source-spec/blob/master/routing_basic/doc/crp.md), [discussions](https://github.com/Telenav/open-source-spec/blob/master/routing_basic/resource/presentations/modern_routing_alg_09242018_reduced_size.pptx)), CCH, ATL, TDR([article](https://github.com/Telenav/open-source-spec/blob/master/routing_basic/doc/time_dependent_routing.md))
- [17Q3 ~ 17Q4] Summarize routing strategy Telenav used in the past([discussions](https://github.com/Telenav/open-source-spec/blob/master/routing_basic/resource/presentations/route_preprocessing_overview_11302017.pptx)).  Identify the production scope needed in the future.

## Backlog
- Evaluate the strategy of build EV friendly routing with OSRM(To be grooming)
- Evaluate the strategy of map making using matcher service(To be grooming)

## Meeting Memo
- [05092019](https://github.com/Telenav/osrm-backend/issues/59)
