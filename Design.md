## Table of Contents

1. [UML Class Diagrams](#uml-class-diagrams)
   - [Frontend](#frontend-class-diagram)
   - [Backend](#backend-class-diagram)
   - [Fetcher](#fetcher-class-diagram)
2. [UML Sequence Diagrams](#uml-sequence-diagrams)
   - [Frontend](#frontend-sequence-diagram)
   - [Backend](#backend-sequence-diagram)
   - [Fetcher](#fetcher-sequence-diagram)

# UML Class Diagrams

## Frontend <a id="frontend-class-diagram" name="frontend-class-diagram"></a>

```mermaid
classDiagram
  class App {
      +initialize()
      +render()
  }

  class MapView {
      +renderMap()
      +addLayer(DataLayer)
      +applyTimeFilter(startDate: Date, endDate: Date)
  }

  class DataLayer {
      +addDataPoint(DataPoint)
      +filterByDate(startDate: Date, endDate: Date)
  }

  class DataPoint {
      +latitude: float
      +longitude: float
      +value: float
      +timestamp: Date
  }

  class AirPollutionDataPoint {
      +facilityName String
  }

  class WaterQualityDataPoint {
      +facilityName String
  }

  class WastewaterReleaseDataPoint {
      +municipality String
  }

  class UIControls {
      +addFilter()
      +removeFilter()
  }

  class TimePeriodSelector {
      +startDate: Date
      +endDate: Date
      +startDateChange(newDate Date)
      +endDateChange(newDate Date)
  }

  class ExceedanceService {
      +getAllExceedances(): Promise<Exceedance[]>
      +getExceedance(id: Number): Promise<Exceedance>
  }

  class IndustrialWastewaterService {
      +getAllIndustrialWastewaterEntries(): Promise<IndustrialWastewater[]>
  }

  class SiteService {
      +getAllSites(): Promise<Site[]>
      +getSite(id: Number): Promise<Site>
  }

  class SiteLocationService {
      +getAllSiteLocations(): Promise<SiteLocation[]>
      +getSiteLocationByAddress(address: String): Promise<SiteLocation>
  }

  class ContaminantService {
      +getAllContaminants(): Promise<Contaminants[]>
      +getContaminantByName(name: String): Promise<Contaminants[]>
  }

  class StreamService {
      +getAllStreams(): Promise<Stream[]>
      +getAllSampledStreams(): Promise<Stream[]>
      +getStream(id: Number): Promise<Stream>
  }

  class WaterQualitySampleService {
      +getAllWaterQualitySamples(): Promise<WaterQualitySample[]>
      +getWaterQualitySampleForStation(station: String): Promise<WaterQualitySample>
  }

  class StreamParameterService {
      +getAllStreamParameters(): Promise<StreamParameter[]>
  }

  App --> MapView
  App --> UIControls
  UIControls --> TimePeriodSelector
  MapView --> DataLayer
  DataLayer o--> DataPoint
  DataPoint <|-- AirPollutionDataPoint
  DataPoint <|-- WaterQualityDataPoint
  DataPoint <|-- WastewaterReleaseDataPoint

  MapView --> ExceedanceService
  MapView --> IndustrialWastewaterService
  MapView --> SiteService
  MapView --> SiteLocationService
  MapView --> ContaminantService
  MapView --> StreamService
  MapView --> WaterQualitySampleService
  MapView --> StreamParameterService


```

## Backend <a id="backend-class-diagram" name="backend-class-diagram"></a>

```mermaid
classDiagram
  class BackendApp {
      +run()
  }

  class AirEmissionsController {
      +getAllContaminants()
      +getContaminantById(id)
      +getContaminantByName(name)
  }

  class ExceedanceController {
      +getAllExceedances()
      +getExceedanceById(id)
  }

  class IndustrialWastewaterController {
      +getAllIndustrialWastewater()
  }

  class SiteController {
      +getAllSites()
      +getSiteById(id)
  }

  class SiteLocationController {
      +getAllSiteLocations()
      +getSiteByAddress(address)
  }

  class StreamController {
      +getAllStreams()
      +getAllStreamsWithRecordedSamples()
      +getStreamById(id)
  }

  class StreamParameterController {
      +getAllStreamParameters()
      +getStreamParameterById(id)
      +getStreamParameterByCode(code)
  }

  class WaterQualitySampleController {
      +getAllWaterQualitySamples()
      +getWaterQualitySampleById(id)
      +getOneSampleForStation(station)
  }

  class ContaminantService {
      +getAllContaminants()
      +getContaminantById(id)
      +getContaminantByName(name)
  }

  class ExceedanceService {
      +getAllExceedances()
      +getExceedanceById(id)
  }

  class IndustrialWastewaterService {
      +getAllIndustrialWastewater()
  }

  class SiteService {
      +getAllSites()
      +getSiteById(id)
  }

  class SiteLocationService {
      +getAllSiteLocations()
      +getSiteByAddress(address)
  }

  class StreamService {
      +getAllStreams()
      +getAllStreamsWithRecordedSamples()
      +getStreamById(id)
  }

  class StreamParameterService {
      +getAllStreamParameters()
      +getStreamParameterById(id)
      +getStreamParameterByCode(code)
  }

  class WaterQualitySampleService {
      +getAllWaterQualitySamples()
      +getWaterQualitySampleById(id)
      +getOneSampleForStation(station)
  }

  class Contaminant {
      +id: int
      +contaminant: String
      +unit: String
      +averageMinimum: BigDecimal
      +averageMaximum: BigDecimal
      +contaminantLimit: BigDecimal
  }

  class Exceedance {
      +id: int
      +siteId: int
      +exceedanceType: String
      +startDate: Date
      +endDate: Date
      +contaminant: String
      +contaminantLimit: BigDecimal
  }

  class IndustrialWastewater {
      +id: int
      +facility: String
      +parameterName: String
      +value: BigDecimal
      +unitOfMeasure: String
  }

  class Site {
      +id: int
      +owner: String
      +address: String
  }

  class SiteLocation {
      +address: String
      +latitude: float
      +longitude: float
  }

  class Stream {
      +id: int
      +station: String
      +name: String
      +latitude: float
      +longitude: float
  }

  class StreamParameter {
      +id: int
      +parameter: String
      +average: BigDecimal
  }

  class WaterQualitySample {
      +id: int
      +station: String
      +parameter: String
      +result: String
      +unit: String
  }

  class DatabaseConnection {
      +connect()
      +executeQuery(query)
      +close()
  }

  class ContaminantRepository {
      +findByContaminant(name)
  }

  class ExceedanceRepository
  class IndustrialWastewaterRepository
  class SiteRepository
  class SiteLocationRepository
  class StreamRepository {
      +findAllStationsWithRecords()
  }

  class StreamParameterRepository {
      +findByParameterCode(code)
  }

  class WaterQualitySampleRepository {
      +findOneSampleForStation(station)
  }

  BackendApp --> AirEmissionsController
  BackendApp --> ExceedanceController
  BackendApp --> IndustrialWastewaterController
  BackendApp --> SiteController
  BackendApp --> SiteLocationController
  BackendApp --> StreamController
  BackendApp --> StreamParameterController
  BackendApp --> WaterQualitySampleController

  AirEmissionsController --> ContaminantService
  ExceedanceController --> ExceedanceService
  IndustrialWastewaterController --> IndustrialWastewaterService
  SiteController --> SiteService
  SiteLocationController --> SiteLocationService
  StreamController --> StreamService
  StreamParameterController --> StreamParameterService
  WaterQualitySampleController --> WaterQualitySampleService

  ContaminantService --> ContaminantRepository
  ExceedanceService --> ExceedanceRepository
  IndustrialWastewaterService --> IndustrialWastewaterRepository
  SiteService --> SiteRepository
  SiteLocationService --> SiteLocationRepository
  StreamService --> StreamRepository
  StreamParameterService --> StreamParameterRepository
  WaterQualitySampleService --> WaterQualitySampleRepository

  ContaminantRepository --> Contaminant
  ExceedanceRepository --> Exceedance
  IndustrialWastewaterRepository --> IndustrialWastewater
  SiteRepository --> Site
  SiteLocationRepository --> SiteLocation
  StreamRepository --> Stream
  StreamParameterRepository --> StreamParameter
  WaterQualitySampleRepository --> WaterQualitySample

```

## Fetcher <a id="fetcher-class-diagram" name="fetcher-class-diagram"></a>

```mermaid
classDiagram
    class DataFetcher {
        +host: String
        +api_key: String
        +get_data(endpoint: String): List[Dict]
    }

    class DataInserter {
        <<abstract>>
        +insert_data(data: List[Dict])
    }

    class AirEmissionsDataInserter {
        +insert_data(data: List[Dict])
        +parse_row(row: Dict): Tuple
    }

    class WaterQualityDataInserter {
        +insert_data(data: List[Dict])
        +parse_row(row: Dict): Tuple
    }

    class WastewaterDataInserter {
        +insert_data(data: List[Dict])
        +parse_row(row: Dict): Tuple
    }

    class StreamDataInserter {
        +insert_data(data: List[Dict])
        +parse_row(row: Dict): Tuple
    }

    class WaterQualitySampleDataInserter {
        +insert_data(data: List[Dict])
        +parse_row(row: Dict): Tuple
    }

    class DatabaseConnection {
        +get_cursor(): Cursor
        +commit()
        +close()
    }

    class GeocodingService {
        +format_address(address: String): String
        +geocode(address: String): Location | None
    }

    class Location {
        +address: String
        +lat: float
        +lon: float
    }

    DataFetcher --> DatabaseConnection
    DataFetcher --> DataInserter
    DataInserter <|-- AirEmissionsDataInserter
    DataInserter <|-- WaterQualityDataInserter
    DataInserter <|-- WastewaterDataInserter
    DataInserter <|-- StreamDataInserter
    DataInserter <|-- WaterQualitySampleDataInserter
    DataInserter --> DatabaseConnection
    DataFetcher --> GeocodingService
    GeocodingService --> Location


```


# UML Sequence Diagrams

## Frontend <a id="frontend-sequence-diagram" name="frontend-sequence-diagram"></a>

```mermaid
sequenceDiagram
    title Viewing wastewater facility details
    actor User
    participant UserInterface
    participant Backend

    User->>UserInterface: View map
    UserInterface->>Backend: Request facility locations
    activate Backend
    Backend-->>UserInterface: Return facility locations
    deactivate Backend
    UserInterface->>User: Display map tacks for each facility

    User->>UserInterface: Click on facility marker to view details
    UserInterface->>Backend: Request facility emission data
    activate Backend
    Backend-->>UserInterface: Return facility emission data
    deactivate Backend
    UserInterface->>User: Display popup with detailed emission data
```



```mermaid
sequenceDiagram
    title Viewing Averages and Regulatory Compliance Graph
    actor User
    participant UserInterface
    participant Backend

    User->>UserInterface: Open home page
    UserInterface-->>User: Displays home page

    User->>UserInterface: Click on "View Graphs" button
    activate UserInterface
    UserInterface-->>User: Display /graphs page with 'loading...' placeholders
    

    UserInterface->>Backend: Request contaminant data
    deactivate UserInterface
    activate Backend
    Backend-->>UserInterface: Return contaminant data
    deactivate Backend


    activate UserInterface
    UserInterface->>User: Create & show contaminant averages and complicance graph
    deactivate UserInterface
```


## Backend <a id="backend-sequence-diagram" name="backend-sequence-diagram"></a>

```mermaid
sequenceDiagram
    title Sequence Diagram for Backend
    participant Client
    participant Backend
    participant Database

    Client->>Backend: Request facility locations
    activate Backend
    Backend->>Database: Query all facility names and locations
    deactivate Backend
    activate Database
    Database-->>Backend: Return all facility names and locations
    deactivate Database
    Backend-->>Client: Send facility location data

    Client->>Backend: Request facility emission data
    activate Backend
    Backend->>Database: Query emission data for this facility
    deactivate Backend
    activate Database
    Database-->>Backend: Return facility emission data
    deactivate Database
    Backend-->>Client: Send facility emission data
```

## Fetcher <a id="fetcher-sequence-diagram" name="fetcher-sequence-diagram"></a>

```mermaid
sequenceDiagram
    title Fetching and storing data from the data service
    participant Fetcher
    participant Database
    participant DataService
    participant GeocodingAPI

    Fetcher->>DataService: Fetch emission and pollution data
    activate DataService
    DataService->>Fetcher: Return latest data
    deactivate DataService

    %% This oversimplifies it since it does not do it for all types of data
    loop for each data row
        alt there are not any coordinates saved for this address
            Fetcher->>Database: Select coordinates by address
            activate Database
            Database->>Fetcher: Return nothing
            deactivate Database
            Fetcher->>GeocodingAPI: Fetch the coordinates for this address
            activate GeocodingAPI
            GeocodingAPI->>Fetcher: Return coordinates
            deactivate GeocodingAPI
            Fetcher-->>Database: Save the coordinates of this address
        else there are coordinates saved for this address
            Fetcher->>Database: Select coordinates by address
            activate Database
            Database->>Fetcher: Return the coordinates
            deactivate Database
        end

        Fetcher->>Database: Insert row into the proper table
    end
```
