```mermaid
    graph TD;
        A[User] --> B[Web Server];
        B --> C[Application Server];
        C --> D[Database];
        A --> E[Load Balancer];
        E --> B;
```