Welcome to the sis wiki!

# SIS Architecture
## Frontend/User Display (And)"Another user display"
This layer is responsible for presenting the data to the user and allowing them to interact with the system.
The user interface (UI) may be implemented using HTML, CSS, JavaScript, or other web technologies.
The frontend layer communicates with the logic layer through APIs or server-side code.
Logic Layer/Sensor Integration API (SenPI)
This layer is responsible for integrating the sensors into the system and collecting the data.
The algorithms and drivers are used to communicate with the sensors, and the data is processed and prepared for storage and analysis.
The logic layer includes the APIs or server-side code that communicate with the frontend and data layers.
Data Layer/Database (Name Unknown to be Determined)
This layer is responsible for storing and retrieving data.
The SQLite3 database is used to store the sensor data in a structured and efficient manner.
The data layer includes the APIs or server-side code that interact with the database and expose the data to the logic layer.
Concepts
Sensors
Devices that collect data and send it to the system for processing and analysis.
May include temperature sensors, humidity sensors, motion sensors, etc.
Algorithms
A set of rules or instructions used to process data and perform calculations.
In this system, the algorithms are used to process the data collected by the sensors and prepare it for storage and analysis.
Drivers
Software components that enable communication between hardware devices and the operating system.
In this system, the drivers are used to communicate with the sensors and collect the data they provide.
APIs
Application Programming Interfaces are sets of protocols, routines, and tools for building software applications.
In this system, APIs are used to communicate between the frontend, logic, and data layers.
SQLite3
A lightweight, serverless, self-contained database engine that is widely used in small-scale applications.
In this system, SQLite3 is used to store and retrieve the sensor data in a structured and efficient manner.
User Interface (UI)
The interface through which the user interacts with the system.
In this system, the UI is implemented using web technologies and allows the user to view the sensor data and interact with the system.