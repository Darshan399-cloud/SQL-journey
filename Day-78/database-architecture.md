# Database Architecture

## 1. What is Database Architecture?

Database architecture describes how users, applications, and database servers are organized and communicate with each other.

Example:

When a user logs in to an application:

1. User enters username and password.
2. Application receives the request.
3. Application communicates with the database.
4. Database checks the stored information.
5. Application returns the response to the user.

## 2. 1-Tier Architecture

In 1-Tier architecture, the user, application, and database work within the same system.

Example:
- A developer working directly with a local database.
- MySQL installed on a personal computer.

Structure:

User + Application + Database

Advantages:
- Simple architecture.
- Easy to develop and test.
- No network communication required for local access.

Disadvantages:
- Not suitable for large applications.
- Limited scalability.
- Difficult to manage multiple users.

## 3. 2-Tier Architecture

In 2-Tier architecture, the client application communicates directly with the database server.

Structure:

Client Application 