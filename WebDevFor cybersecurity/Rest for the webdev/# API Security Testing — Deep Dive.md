# API Security Testing — Deep Dive

## 1. What Is an API?

An API (Application Programming Interface) allows software components to communicate.

Example:

A mobile banking application sends a request to a server to retrieve an account balance. The server processes the request and returns a response, often in JSON.

Example request:

```
GET /api/profile HTTP/1.1
Host: example.test
Authorization: Bearer YOUR_TEST_TOKEN
```

Example response:

```
{
  "id": 101,
  "username": "alex",
  "email": "alex@example.test"
}
```

The examples use placeholder data and a fictional domain.

## 2. Common API Types

- REST APIs — commonly use HTTP methods and JSON.
    
- GraphQL APIs — allow clients to request structured data through queries.
    
- SOAP APIs — commonly exchange XML messages.
    
- WebSocket APIs — support ongoing, bidirectional communication.
    

The security principles in this note apply broadly, although the testing techniques differ by API type.

## 3. Important HTTP Methods

|Method|Common purpose|
|---|---|
|GET|Retrieve information|
|POST|Submit data or initiate an operation|
|PUT|Replace a resource|
|PATCH|Partially update a resource|
|DELETE|Delete a resource|
|OPTIONS|Discover supported communication options|

An HTTP method does not guarantee that the server implements its expected behavior securely. Always inspect the actual application behavior.

## 4. Common API Vulnerabilities

### A. Broken Object-Level Authorization (BOLA)

BOLA occurs when an API fails to verify whether the requesting user is allowed to access a particular object.

Example:

```
GET /api/orders/1001
```

A user is authorized to access order `1001`. The tester changes the identifier to `1002`, which belongs to another test account.

If the API returns another user's order without proper authorization, this may indicate BOLA.

**Prevention:** Check permissions for every requested object on the server.

### B. Broken Function-Level Authorization

A user can access an operation or function that should be restricted to another role.

Example: A regular user can invoke an administrative endpoint.

**Prevention:** Enforce role and permission checks on the server for every sensitive operation.

### C. Excessive Data Exposure

The API returns more information than the client needs.

Example: A profile endpoint returns internal notes or sensitive account fields that the interface never displays.

**Prevention:** Return only the fields required for the operation.

### D. Mass Assignment

The application automatically maps user-supplied fields to internal object properties.

A user may submit an unexpected field, such as `role`, and the application may update a property that should be restricted.

**Prevention:** Allowlist writable fields and enforce permissions on sensitive properties.

### E. Broken Authentication

Weak login, token validation, password-reset, or session-handling logic may allow unauthorized access.

**Prevention:** Use established authentication mechanisms and validate credentials and tokens correctly.

### F. Unrestricted Resource Consumption

An API may accept excessively large requests, expensive queries, or too many requests.

**Prevention:** Apply appropriate rate limits, pagination, request-size limits, timeouts, and resource controls.

## 5. API Testing Workflow with Burp Suite

Only test systems you own or are explicitly authorized to assess.

1. Open the authorized API application through Burp's configured proxy.
    
2. Browse the application's normal features.
    
3. Review captured requests in **Proxy → HTTP history**.
    
4. Identify API endpoints, parameters, methods, and authentication tokens.
    
5. Send relevant requests to **Repeater**.
    
6. Establish a baseline response.
    
7. Change one parameter at a time.
    
8. Check whether the server correctly enforces authentication and authorization.
    
9. Record evidence and remediation.
    

### Example: Object-Level Authorization

Suppose your own test account can access:

```
GET /api/orders/1001
```

Create or use a second test account and establish which orders each account is allowed to access.

Check whether changing an object identifier allows access to data outside the current account's permissions.

A different identifier returning a successful response is not enough by itself to prove BOLA; confirm that the object belongs to a different account and that access was not intended.

## 6. Authentication vs. Authorization

- **Authentication:** Who are you?
    
- **Authorization:** What are you allowed to do?
    

An API may correctly authenticate a user but still contain authorization vulnerabilities.

For example, a user may have a valid token but should not be allowed to access another customer's invoice.

## 7. API Security Checklist

- Inventory available endpoints.
    
- Identify authentication requirements.
    
- Test object-level authorization using controlled accounts.
    
- Test function-level authorization.
    
- Review fields returned by responses.
    
- Check whether unexpected fields can be modified.
    
- Review rate limits and resource controls.
    
- Check token handling and expiration.
    
- Verify error messages do not reveal sensitive information.
    
- Document evidence, impact, and remediation.
    

## 8. PortSwigger Practice

- [API Testing](https://portswigger.net/web-security/api-testing)
    
- [Access Control](https://portswigger.net/web-security/access-control)
    
- [Authentication](https://portswigger.net/web-security/authentication)
    

Start with API discovery and access-control concepts, then progress to labs that involve changing requests and comparing responses.

## 9. Quick Revision

- APIs expose application functionality through defined interfaces.
    
- BOLA concerns access to individual objects.
    
- Broken function-level authorization concerns access to restricted operations.
    
- Mass assignment can expose sensitive object properties to modification.
    
- Always enforce authorization on the server.
    

## What Comes Next?

**CORS Misconfiguration and Testing**