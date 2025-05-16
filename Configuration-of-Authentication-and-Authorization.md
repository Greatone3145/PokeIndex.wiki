# Overview
This section outlines the key design decisions behind our backend authentication and authorization setup. It provides a high-level view of how we handle secure access and user validation.

# Authentication Flow
1. The front-end/client sends a request.  
2. The request is received by our `Servlet`.  
3. The `SecurityService` evaluates the request:  
   - If authentication is required, the service verifies the token and extracts relevant payload data.  
   - If authentication is not required, the request is passed directly to the appropriate endpoint.  
4. The endpoint processes the request and proceeds with its logic.  
