# Project Architecture

## Overview
Movies App is an iOS application that allows users to explore a collection of movies, view their details, and fetch relevant metadata such as genres and release dates. The app follows a **Clean Architecture** approach using the **MVVM (Model-View-ViewModel) pattern** to ensure modularity, testability, and scalability.

---

## Architecture
### Clean Architecture + MVVM
The project is structured to separate concerns and promote a clean, maintainable codebase. The main layers are:

- **Presentation Layer (Views & ViewModels)**
  - Handles UI logic and user interactions.
  - Implements SwiftUI components.
  - Uses `@Published` properties to manage state and trigger UI updates.

- **Domain Layer (Use Cases & Models)**
  - Defines business logic.
  - Contains **use cases** that act as the bridge between repositories and view models.

- **Data Layer (Repositories & DTOs)**
  - Handles data fetching from external APIs.
  - Converts **DTOs (Data Transfer Objects)** into internal models for the app.

- **Core Layer (Utilities, Extensions, Helpers)**
  - Contains shared functionality such as networking and error handling.

---

## Technologies Used
- **Swift** – Main programming language.
- **SwiftUI** – UI framework for building views.
- **Combine** – Reactive programming framework used for handling asynchronous operations.
- **URLSession** – Used for networking.
- **Nuke** – Library for efficient image downloading and caching.
- **Sourcery** – Used for automatic mock generation in tests.
- **XCUnitTests** – Used for writing unit tests.

---

## Key Features
- Fetch and display a list of movies.
- Fetch and map movie genres dynamically.
- Display movie details with poster images.
- Handle API errors gracefully.
- Load additional movie data dynamically as the user scrolls.
- Unit tests to ensure reliability.

---

## UML Class Diagram
![Class diagram](https://github.com/carlosmolina19/movies-code-challenge/blob/develop/docs/movies-list-scene.drawio.png)
[Download](https://github.com/carlosmolina19/movies-code-challenge/blob/develop/docs/movies-list-scene.drawio)
---

## Folder Structure
```
📂 MoviesApp
│
├── 📂 Presentation (SwiftUI Views, ViewModels, State)
│   ├── 📂 Factories
│   ├── 📂 States
│   ├── 📂 ViewModels
│   ├── 📂 Views
│
├── 📂 Domain (Use Cases & Models)
│   ├── 📂 UseCases
│   ├── 📂 Models
│
├── 📂 Data (Repositories & DTOs)
│   ├── 📂 DTOs
│   ├── 📂 Repositories
│
├── 📂 Core (Utilities, Extensions, Helpers)
│
├── 📂 Tests (Unit Tests & Mocks)
```

---


## Testing Strategy
### Unit Tests
- **ViewModel Tests** – Ensures correct state management.
- **UseCase Tests** – Validates business logic.
- **Repository Tests** – Ensures correct API response handling.
- **Mocking** – Uses **Sourcery** to auto-generate mocks for better test isolation.

### How to Run Tests
```
Cmd + U (Run Tests in Xcode)
```

---

## Contributions

We are open to contributions and welcome any help that improves the project. If you're interested in contributing, please

1. Create a new branch.
2. Implement your changes.
3. Submit a PR following the project’s PR template.

---

## Future Improvements

* Add a search feature to allow users to find movies more easily.
* Implement local storage with caching to improve performance and reduce unnecessary network requests.
* Set up Fastlane to streamline our CI/CD process and automate builds.

---

## Conclusion
This project is structured with **Clean Architecture and MVVM**, making it scalable and maintainable. By using **SwiftUI, Combine, and a modular approach**, we ensure a seamless user experience and smooth data handling from API to UI.

