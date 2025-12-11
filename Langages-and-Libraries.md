# Aquametric Project Languages and Libraries

Welcome to the Aquametric Project Languages and Libraries documentation. This guide outlines the programming languages, third-party libraries, database, and testing frameworks used in our software project.

## Table of Contents
1. [Programming Languages](#programming-languages)
   - [TypeScript](#typescript)
   - [Java](#java)
   - [Python](#python)
2. [Third-Party Libraries](#third-party-libraries)
3. [Database](#database)

## Programming Languages

### TypeScript
- Description: JavaScript is a high-level, dynamic programming language commonly used for web development. TypeScript, its superset, offers static typing to improve developer experience and reduce runtime errors. 
- Usage: In the Aquametric project, TypeScript is used exclusively for the frontend, ensuring safer and more manageable code when building user interfaces in React.js.

### Java
- Description: Java is a class-based, object-oriented language that is widely used for building scalable backend systems.
- Usage: In the Aquametric project, Java powers the backend through the Spring Boot framework, handling core operations and server-side processing.

### Python
- Description: Python is a versatile and readable language, well-suited for data processing.
- Usage: Python is used for building the data fetcher service in Aquametric, leveraging the FastAPI framework to efficiently handle API requests and data retrieval tasks.

## Third-Party Libraries

As we develop our project and add third party libraries, they will be documented here.

### [MUI](https://mui.com/)
- Description: MUI is a comprehensive suite of UI tools for React.
- Usage: We will use MUI to design a good-looking, simple UI rather than develop UI components ourselves.

### [React Leaflet](https://react-leaflet.js.org/)
- The React Leaflet library provides a diverse range of mapping functions for React projects.
- React Leaflet will be used to develop the portions of the project related to mapping functionality.

### [date-fns](https://date-fns.org)
- This Javascript library provides tools for effectively utilizing and manipulating JavaScript Date objects.
- date-fns is used as the date and time library for the [MUI Date Picker Component](https://mui.com/x/react-date-pickers/date-picker/), which is used to enable filtering items on the map by time period.


## Database

### MariaDB
MariaDB is a robust and open-source relational database management system that is highly compatible with MySQL. MariaDB is the primary database for the Aquametric project, storing and managing application data securely and efficiently.
