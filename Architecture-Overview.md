## Architecture Overview

The Brentwood Food Menu application is built with a modern, modular frontend that communicates with a powerful backend-as-a-service (BaaS) platform. This design separates concerns, making the application scalable, maintainable, and easy to update.

### Frontend Architecture

The frontend is built with vanilla JavaScript, leveraging ES Modules to separate logic into distinct, manageable files.

* `main.js`: The central controller of the application. It manages the application's **state** (like the current menu data and user login status) and initializes all event listeners and real-time data connections.
* `ui.js`: This file is responsible for everything the user sees. It contains all the functions for rendering HTML, showing/hiding modals, and updating the DOM when the state changes. It is kept separate from the core logic to make styling and layout changes easier.
* `firebase.js`: This module acts as a dedicated data layer. It abstracts away all direct communication with Firebase services, providing simple functions like `saveMenu()` or `handleSignIn()` to the rest of the application.
* `config.js`: Securely stores the Firebase project keys and is imported where needed.

### Backend Architecture (Firebase)

The application leverages the Google Firebase platform to provide backend services without the need for a traditional server.

* **Firestore**: A NoSQL cloud database that stores the weekly menu data. Its real-time capabilities are key to the application's instant updates.
* **Firebase Authentication**: Provides a secure and easy-to-implement user authentication system for the admin login.
* **Firebase Hosting**: Hosts all the static assets (HTML, CSS, JS) of the application, providing a fast and reliable CDN.

### System Components Diagram

This diagram illustrates the high-level components and their interactions.


![Screenshot 2025-06-27 at 11 25 43 AM](https://github.com/user-attachments/assets/5eff81d3-6653-454d-a33a-98e2d725705b)
