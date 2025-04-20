# Software Architecture & Design
This section outlines the architectural design and layered structure of the mobile application, providing an overview of the components and their interactions.
## Architecture

![Architecture](https://github.com/user-attachments/assets/fbac6bc0-a155-43f5-8154-a32c61112685)

### Client Layer:
The Client Layer comprises the React Native mobile application's user interfaces and client-side logic. Users (subscribers, users, and admins) interact directly with the app through this layer. It's responsible for presenting data, capturing user input, and communicating with the Access Layer. Key functionalities include displaying event listings, showing notification feeds, allowing users to register and log in, and enabling admins to manage events. The user experience is designed to be consistent across both Android and iOS platforms.

### Access Layer:
The Access Layer acts as the bridge between the React Native mobile application (Client Layer) and the core application logic within the Service Layer. This layer handles communication protocols (primarily RESTful APIs), request routing, and security. It might include an API Gateway to manage authentication, authorization, and traffic shaping. This layer ensures that only authorized requests from the mobile app reach the Service Layer and protects the backend from malicious or excessive traffic. In React Native, this layer is primarily implemented using JavaScript code that makes API calls to the backend services.

### Service Layer
The Service Layer encapsulates the core business logic and functionalities of the application. It receives requests from the Access Layer, processes them, interacts with the Database Layer to retrieve or persist data, and orchestrates operations. The Service Layer includes modules such as:
* **Authentication Service (Firebase Authentication)**: Handles user registration, login, and authentication. It leverages Firebase Authentication for secure user management.
* **User Management Service**: Manages user profiles, roles, and permissions.
* **Event Service**: Provides functionalities related to events, including:
    1. Add Event: Creates a new event.
    2. Edit Event: Modifies an existing event.
    3. Delete Event: Removes an event.
* **Notification Service**:Manages the creation and delivery of notifications to users.
   *  Send Notification: Sends a notification to a specific user or a group of users.
* **Push Notification Service (Firebase Cloud Messaging)**:Facilitates the delivery of push notifications to users' mobile devices via Firebase Cloud Messaging (FCM). It is triggered by the Notification Service.

### Database Layer:
The Database Layer is responsible for persisting and retrieving data using Firebase Cloud Firestore. It interacts with the Service Layer to store and retrieve data required by the application's functionalities. The database is structured using collections such as:
*    **Users**: Stores user profile information (UID, email, display name, role).
*    **Events**: Stores event details (title, description, location, start time, end time, creator).
*    **Notifications**: Stores notifications (user ID, type, title, body, data, read status).

## DataBase Design

![Design DB](https://github.com/user-attachments/assets/1e4e047e-d094-4d0f-ba81-095da64dbfd0)
## Database: Firebase Cloud Firestore (NoSQL Document Database)
The database is implemented using Firebase Cloud Firestore, a NoSQL document-based database service. Data is organized into collections, and each item within a collection is a document.
### Collections:
### * Users Collection:



