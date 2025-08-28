# User Management Quanta

## Components and Responsibilities

### User Service
- Manages the core user profiles, including user creation, password resets, and account status.  
- Handles the registration and login processes in conjunction with the Auth Service.  

### Auth Service (Authentication + Authorization)
- **Authentication**  
  - Secures user login and session management by verifying credentials and issuing access tokens.  
  - Ensures a robust and secure login process for all user roles.  
- **Authorization**  
  - Enforces Role-Based Access Control (RBAC) by validating a user's permissions against the requested action or resource.  
  - Ensures that users (e.g., Store Managers, Employees) can only access data and features relevant to their roles.  
- Acts as the **security gateway** for the platform by combining identity verification and access enforcement.  

### Role & Permission Service
- Defines and manages the different user roles (e.g., Store Admin, Store Manager, Employee) and their associated permissions.  
- Allows administrators to easily assign and modify roles for individual users, ensuring system adaptability.  

---

## Driving Architectural Characteristics

### Top 3
1. **Availability** – User management is the entry point into the platform. Any downtime prevents employees, managers, or admins from accessing the system, leading to business continuity risks. High availability mechanisms (redundancy, failover, clustering) are therefore critical.  

2. **Security** – As the gateway to all system functionalities and sensitive data, security is non-negotiable. A robust RBAC system must prevent unauthorized access and enforce least-privilege access to protect business operations.  

3. **Performance** – User login, authentication, and role validation must be fast and efficient. Delays in authentication or authorization degrade user experience and slow down store operations. Optimizations such as caching, token-based auth, and efficient permission lookups are key.  

---

## Other Driving Characteristics
- **Maintainability** – The ability to add new roles or change permissions easily is vital for adaptability to evolving business structures.  
- **Usability** – The administrator interface for managing users must be intuitive to reduce misconfiguration risks.  
- **Auditability** – A detailed audit trail of all user management actions (role changes, account status updates) must be maintained to ensure accountability and compliance.  
- **Scalability** – The system must support growth from a few stores to thousands of employees and managers without degradation in performance.  

---

## Architectural Style
- **Microservices + Events between other services**  

---

## Trade-offs - Mitigation strategies
- Please refer to this ADR  
