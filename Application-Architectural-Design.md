Design philosophy
-

The application follows the Model–View–ViewModel (MVVM) architectural pattern, as illustrated in the accompanying diagram. This design separates the user interface from the application’s business logic and data management, making the system easier to maintain, test, and extend.

The architecture is divided into three main components:

* **Model** – Represents the application’s data and core business rules. It is responsible for communicating with data sources such as databases, APIs, or local storage.
* **View** – Represents the user interface. It displays information to the user and forwards user interactions, without containing the main business logic.
* **ViewModel** – Acts as an intermediary between the View and the Model. It prepares and exposes data for the interface, handles user actions, and manages the application state.

In this structure, the View communicates with the ViewModel through data binding or observable state. When the user performs an action, the ViewModel processes it and interacts with the Model when necessary. Any changes in the data or application state are then propagated back to the View, allowing the interface to update automatically.

This separation of responsibilities reduces dependencies between components and promotes a clean, modular design. As a result, individual parts of the application can be developed, tested, and modified independently, supporting better scalability and long-term maintainability.

Current Architecture
-

The *Artista* application itself needs to handle multiple remote features:

* **The data provider** - An API providing the data which will be displayed to the user.
* **The map services** - As we want to show artworks in a location-based manner, we need a map and a navigation provider
* **The user-data storage** - As Artista is supposed to be able to create between-device consistency for users, a database for User-information is needed.
* **The user authentication** - Having multiple users with persistent profiles requires being able to authenticate users before fetching their data.
* **The routing service** - The users location being the key feature of the application in conjunction with the location of artworks around the user, this service provides path-finding to the user, in order to find an artwork near himself.
* **The geocoder** - A service providing the possibility to resolve a coordinate-based location into an address for user-facing displaying of location information.

All of those aspects require different interfaces through which to communicate. The diagram bellow tries to illustrate in a simple manner, how the main modules of the app interact with each other and the outside world.

<img src="https://github.com/cs311-artista/artista/raw/main/resources/architecture_v3.png?v=2" alt="Artista architecture diagram" width="1200">
