# User Management Quanta

## Components and Responsibilities

### User Service
- Manages the core user profiles, including user creation, password resets, and account status.  
- Handles the registration and login processes in conjunction with the Authentication Service.  

### Authentication Service
- Secures user login and session management by verifying credentials and issuing access tokens.  
- Ensures a robust and secure login process for all user roles.  

### Authorization Service
- Enforces Role-Based Access Control (RBAC) by checking a user's permissions against the requested action or resource.  
- Provides the core security layer, ensuring a Store Manager can only access their store's data, and an employee only their alerts.  

### Role & Permission Service
- Defines and manages the different user roles (e.g., Store Admin, Store Manager, Employee) and their associated permissions.  
- Allows an administrator to easily assign and modify roles for individual users, ensuring system adaptability.  

---

## Driving Architectural Characteristics

### Top 3
1. **Security** – As the gateway to all system functionalities and sensitive data, security is the most critical characteristic. A robust Role-Based Access Control (RBAC) system must be implemented to prevent unauthorized access and data breaches, ensuring each user's access is strictly limited to their role's requirements.  

2. **Maintainability** – The ability to easily add new roles or change permissions is vital for a growing business. A well-designed user management system will allow for quick modifications, ensuring the platform can adapt to evolving organizational structures without a major development effort.  

3. **Usability** – The administrator's interface for managing users must be intuitive and easy to use. A user-friendly system reduces the risk of misconfigurations, which could lead to security vulnerabilities or operational disruptions.  

---

## Other Driving Characteristics
- **Auditability** – A detailed audit trail of all critical user management actions, such as role and permission changes, must be maintained. This ensures accountability and helps in troubleshooting or investigating any security incidents.  
- **Availability** – Users must be able to log in and access their respective functionalities at all times. The user management components must be highly available to prevent system-wide disruptions.  
- **Scalability** – The system must handle a large number of users, from store employees to corporate administrators, without a decline in performance. As the platform is designed for large retail chains, this characteristic is essential for accommodating thousands of users.  

---

## Architectural Style
- **Microservices + Events between other services**  

---

## Trade-offs - Mitigation strategies
- Please refer to this ADR  
