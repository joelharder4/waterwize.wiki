
## System Architecture Diagram

### Diagram

![Screenshot_2024-10-07_093740](uploads/778196a92fb634ca9530f50726b1a0dc/Screenshot_2024-10-07_093740.png)

### Code

```
architecture-beta
    group waterWize(cloud)[WaterWize]

    service frontend(server)[Frontend] in waterWize
    service backend(server)[Backend] in waterWize
    service fetcher(server)[Fetcher] in waterWize
    service db(database)[Database] in waterWize
    service dbStorage(disk)[Database Storage Volume] in waterWize
    service dataService(cloud)[DataService] in waterWize
    junction junctionRight in waterWize

    frontend:B <-- T:backend
    backend:B <--> T:db
    backend:R -- L:junctionRight
    junctionRight:B --> T:fetcher
    dbStorage:T <--> B:db
    fetcher:B <-- T:dataService
    fetcher:L --> R:db
```

## API Endpoint Documentation

| HTTP Verb | CRUD operation | Endpoint | Purpose of Endpoint | User Story Title and Link | Sprint Implemented |
|-----------|----------------|----------|---------------------|---------------------------|--------------------|
| GET | Read | /api/wastewater/industrial-wastewater | Fetch all wastewater data entries. | Correlation Between Emission Sources (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/8) | 6 |
| GET | Read | /api/stream-quality/samples | Fetch all stream quality sample entries. | Stream Monitoring Station Icons (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/28) | 6 |
| GET | Read | /api/stream-quality/samples/{id} | Fetch stream quality sample with id {id} | Stream Monitoring Station Icons (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/28) | 6 |
| GET | Read | /api/stream-quality-monitoring/streams | Fetch all stream entries. | Stream Monitoring Station Icons (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/28) | 6 |
| GET | Read | /api/stream-quality-monitoring/streams/{id} | Fetch stream with id {id} | Stream Monitoring Station Icons (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/28) | 6 |
| GET | Read | /api/air-emissions/sites | Fetch all site/facility entries. | Air Emission Facility Icons (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/27) | 6 |
| GET | Read | /api/air-emissions/sites/{id} | Fetch site with id {id} | Air Emission Facility Icons (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/27) | 6 |
| GET | Read | /api/air-emissions/exceedances | Fetch all facility emission exceedance entries. | Air Emission Facility Icons (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/27) | 6 |
| GET | Read | /api/air-emissions/exceedances/{id} | Fetch emission exceedance entry with id {id} | Air Emission Facility Icons (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/27) | 6 |
| GET | Read | /api/air-emissions/contaminants | Fetch all contaminant entries. | Interactive Emission Sources (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/2) | 7 |
| GET | Read | /api/air-emissions/contaminants/id/{id} | Fetch contaminant entry with id {id} | Interactive Emission Sources (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/2) | 7 |
| GET | Read | /api/air-emissions/contaminants/name/{name} | Fetch contaminant entries with name {name}. Note that one name can correspond to more than one row, where each row represents data captured using different units. | Interactive Emission Sources (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/2) | 7 |
| GET | READ | /api/air-emissions/site-locations | Fetch the location of all air-emissions sites. | Interactive Emission Sources (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/2) | 7 |
| GET | READ | /api/air-emissions/site-locations/{address} | Fetch the location of an individual address that corresponds to a site location. | Interactive Emission Sources (https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/2) | 7 |

