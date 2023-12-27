### 1. How Web Browsers Work

1. The user accesses a website using a web browser by entering a URL (e.g., www.example.com).
2. The browser retrieves the server's IP address by querying the Domain Name System (DNS).
3. The browser establishes a connection with the server using a process known as the 3-Way Handshake.
4. The browser sends an HTTP Request to the server to request data.
5. The server sends back an HTTP Response, containing the requested data.
6. The browser then parses the HTML content received from the server to construct a Document Object Model (DOM) Tree.
7. When a Style tag is encountered during the parsing process, the browser temporarily pauses DOM construction to parse CSS and build a CSS Object Model (CSSOM) Tree.
8. If a script tag is encountered during parsing, the browser hands over control to the JavaScript engine to parse the JavaScript code, create an Abstract Syntax Tree (AST), and execute the script.
9. The browser creates a Render Tree by combining the DOM and CSSOM.
10. The series of steps up to this point is called the Construction phase.
11. During the next phase, the rendering engine calculates the layout of each visible element and places the nodes in the Render Tree accordingly.
12. The UI backend visits each node in the Render Tree and paints the elements on the screen.
13. The nodes of the Render Tree are then composited in the correct order to form the final page.
14. This series of steps is known as the Operation phase.
15. Finally, the web browser displays the fully rendered page to the user.

---

### 2. What is Microservice Architecture (MSA)?

Microservice architecture (MSA) is an architectural style that organizes applications as a collection of loosely coupled services that implement business functions. Each microservice is independent and implements a single business function.
```bash
What is a loosely coupled service?

In the context of services such as software architecture and system design, “loosely coupled” means
A component or service with little or no knowledge of the definitions of other individual components.
Simply put, this means that each component or service operates independently of one another, minimizing direct interaction and dependencies.
```

#### Key concepts and principles
- **Modularity**: Applications are divided into smaller, independent modules (microservices). Each microservice focuses on a specific functionality and operates independently of other microservices.
- **Scalability**: Microservices can scale independently, making it easier to manage resource allocation for the various components of your application.
- **Decentralized Control**: Microservices embrace distributed data management and control, where each service manages its own data and logic.
- **Flexibility of technology stack**: Different microservices can use different technologies and frameworks, so you can use the right tool for the right job.
- **Resiliency**: If one microservice fails, other microservices continue to operate, reducing the risk of system-wide failure.
- **Continuous delivery and deployment**: Microservices support agile development practices, allowing individual services to be updated frequently and deployed quickly without impacting the entire application.

---
