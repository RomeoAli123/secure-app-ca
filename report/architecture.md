```mermaid
flowchart LR
    Client["Windows Browser<br/>or curl"]
    NAT["VirtualBox NAT<br/>Host 8080 to Guest 8080"]
    Proxy["Ubuntu Server VM<br/>Docker Compose<br/>Nginx Reverse Proxy"]
    PublicNet["public_net"]
    PublicApp["Public Application<br/>Internal port 80"]
    ProtectedNet["protected_net"]
    Auth["Authentication"]
    AdminApp["Admin Service<br/>Internal port 80"]
    Logs["Access and Error Logs"]

    Client --> NAT
    NAT -->|"Only published port: 8080"| Proxy

    Proxy -->|"/"| PublicNet
    PublicNet --> PublicApp

    Proxy -->|"/admin/"| ProtectedNet
    ProtectedNet --> Auth
    Auth -->|"Valid: HTTP 200"| AdminApp
    Auth -.->|"Invalid or missing: HTTP 401"| Client

    Proxy --> Logs
```
