<h1 align="center">
<a href="https://tokenly.vercel.app/" style="text-decoration:none; color: inherit;">TOKENLY
</a>
</h1>

</br>
<div align="center">
<div style="display: flex; justify-content: center;">

<a href="https://tokenly.vercel.app/" target="_blank">
<img src="https://res.cloudinary.com/damsamamf/image/upload/v1769081678/isoflow_urqegd.png" alt="Iso Flow" />
</a>

</div>
</div>

## Introduction

_Tokenly_ is an authentication system based on **OAuth** that uses **JSON Web Tokens** (JWT) technology. Its main objective is to manage user registration, login and logout, as well as the persistence of active sessions on multiple devices.

JWTs are generated during the registration process, validated on login, and verified on each request to the backend, allowing users to maintain active sessions securely. The system uses both _access tokens_ and _refresh tokens_, the latter being rotating to enhance security against possible reuses or thefts of tokens, in addition to facilitating more precise control of user sessions.

The project has been developed with **Node.js** and **TypeScript**, and incorporates **Jest** and **Supertest** for running integration tests. In the frontend, **React** with **TypeScript** was used for building the user interface.

## 🔬 Project Structure

The application has **five** main modules:

1. Auth Module
   - Includes the registration controllers (Signup), login (Login) and logout (Logout).
   - It is responsible for user registration via email and password.
   - Manages login using email, password, and a secure cookie containing the _refresh token_ (JWT).
   - Verifies user credentials and determines the management strategy for _refresh tokens_.
   - Handles scenarios such as misuse or theft of tokens, disconnected users, and the generation and sending of new _refresh tokens_ (in the form of secure cookies), along with their corresponding access tokens needed to access protected server resources.

2. Session Module
   - Includes the _Refresh_ controller.
   - This controller is mainly used when the client's _access token_ has expired.
   - The client sends its _refresh token_ via a secure cookie, and the module evaluates situations such as misuse of the token, verification of its validity and ownership, as well as token rotation in the database for subsequent resending to the client.

3. User Module
   - Includes all controllers responsible for managing user settings, such as changing avatar, username, password, and email, as well as logging out on all devices and creating and deactivating users in Tokenly.
   - It also handles the administration and management of user roles.

4. Verification Module
   - Responsible for generating verification codes that allow the user to log in, register, and change their email securely.

5. Notification Module
   - Used by the rest of the modules to send, via email, verification codes and notifications related to critical processes performed by users in Tokenly.

### Frameworks and Libraries Used

Some of the most used _frameworks_ and libraries are:

- **Express**: Web framework for Node.js used for creating the REST API, defining routes, middlewares, and handling HTTP requests and responses.
- **jsonwebtoken**: Used for signing, creating, and validating _JSON Web Tokens_.
- **prisma**: ORM used to perform CRUD operations on the PostgreSQL database.
- **pg**: Library used for connection and communication with the PostgreSQL database.
- **bcrypt**: Used for secure encryption and validation of passwords.
- **cookie-parser**: Allows creating, reading, and sending secure cookies between the server and clients.
- **cors**: Manages cross-domain access policies (_Cross-Origin Resource Sharing_).
- **zod**: Library used for validation and typing of input data on the server.
- **morgan**: Used for logging and monitoring server activity through logs.

A NoSQL version has been developed for MongoDB using:

- **Mongoose**: ODM (Object Data Modeling) library for MongoDB that allows defining schemas and models, performing validations, managing relationships between documents, and facilitating structured and object-oriented CRUD operations.

### Tests and Integration

Each controller has its own integration tests, in addition to shared helper functions that are used in several of these tests.

## 📐 Architecture

Each backend module is designed following a **Hexagonal Architecture** based on classes, which allows a modular, scalable, and easy-to-maintain structure. This approach facilitates migration to other databases (for example, MongoDB) and improves code organization, favoring the adoption of DDD (Domain-Driven Design) and a clearer integration between the domain, providers, and business logic.

- **Infrastructure**: This layer is responsible for direct interaction with the database through repositories. In addition, it includes the specific dependencies of the hexagonal architecture, middlewares, controllers, routes, input validation schemas, configuration files, and log records.

- **Application**: Contains the business logic of each module. In this layer are the services in charge of processing requests from the controllers and communicating with the repositories. It is also where errors are implemented and managed.

- **Domain**: Defines the main entities, as well as the interfaces of the repositories and services used. This layer provides a clear abstraction of the business domain and ensures a coherent separation between business logic and external dependencies.
