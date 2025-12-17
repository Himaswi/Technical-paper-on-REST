## REST (Representational State Transfer) 
### 1. Introduction

REST (Representational State Transfer) is a **software architectural style** used for designing **scalable and maintainable web services**. It was introduced by **Roy Fielding** in his doctoral dissertation in 2000. REST defines a set of rules and constraints for how clients and servers should communicate over the web, usually using the **HTTP protocol**.

RESTful systems are widely used to build **APIs (Application Programming Interfaces)** that allow different applications to communicate with each other in a simple and standard way.

---

### 2. What is a REST API?

A REST API is an API that follows REST principles.  
It allows clients (browser, mobile app, frontend) to interact with server resources using standard HTTP methods.

Examples of resources:
- Users
- Products
- Orders
- Posts

Each resource is identified using a **URL (endpoint)**.

Example:
```http
https://api.example.com/users
```
---
### 3. REST Architectural Constraints

REST is based on the following key constraints:

#### 3.1 Client–Server

- Client and server are separated.

- Client handles UI.

- Server handles data and business logic.

- Improves scalability and flexibility.

#### 3.2 Statelessness

- Each request must contain all required information.

- Server does not store client session data.

Improves reliability and scalability.

#### 3.3 Cacheable

- Responses can be cached to improve performance.

- Reduces server load and network traffic.

#### 3.4 Uniform Interface

- A consistent way to interact with resources.

- Uses standard HTTP methods and status codes.

#### 3.5 Layered System

- Client does not know whether it is communicating with the actual server or an intermediary.

- Improves security and scalability.

### 4. HTTP Methods in REST

| HTTP Method | Purpose | Example |
|------------|---------|---------|
| GET | Retrieve data | Get all users |
| POST | Create a new resource | Add a user |
| PUT | Update an entire resource | Update user details |
| PATCH | Update part of a resource | Update user email |
| DELETE | Remove a resource | Delete a user |

**Example**
```http
GET /users
POST /users
GET /users/1
PUT /users/1
DELETE /users/1
```
---
### 5. REST Resource Naming Best Practices
- Use nouns, not verbs.
- Use plural names.
- Use hierarchical structure.
#### Good examples:
```http
/users
/users/1
/orders/10/items
```
#### Bad example:
```http
/getUserDetails
```
---
### 6. HTTP Status Codes in REST

| Status Code | Meaning |
|-------------|---------|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

---
### 7. Data Formats in REST
REST APIs commonly use:

- JSON (most popular)

- XML (less common)

#### Example JSON response:
```json
{
  "id": 1,
  "name": "Hima",
  "email": "hima@example.com"
}
```
### 8. Advantages of REST

- Simple and easy to understand

- Uses standard HTTP methods

- Scalable and stateless

- Works with multiple data formats

- Platform and language independent

### 9. Disadvantages of REST

- No strict standard enforcement

- Over-fetching or under-fetching data

- Stateless nature may increase request size

### 10. Real World Use Cases of REST

- Social media APIs (Twitter, Instagram)

- Payment gateways

- E-commerce platforms

- Mobile and web applications

- Microservices communication

---
### 11. REST vs SOAP (Comparison Table)

| Feature | REST | SOAP |
|--------|------|------|
| Protocol | HTTP | HTTP, SMTP |
| Data Format | JSON, XML | XML only |
| Complexity | Simple | Complex |
| Performance | Faster | Slower |

- REST is one of the most widely used architectural styles for building web APIs. Its simplicity, scalability, and use of standard HTTP principles make it ideal for modern web and mobile applications. Understanding REST is essential for backend developers, frontend developers, and full-stack engineers.
### Reference 
- https://www.geeksforgeeks.org/node-js/rest-api-introduction/
