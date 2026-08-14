# Security CA Test Results

## Test 1: Public Application Access

- **Purpose:** Confirm that the public application is reachable through the reverse proxy.
- **Method:** Requested `http://localhost:8080/` using curl and opened it in a browser.
- **Expected result:** HTTP 200 and the public application page.
- **Actual result:** The request returned HTTP 200 and the public page loaded successfully.
- **Interpretation:** The public application is operating correctly and is reachable through the reverse proxy.
- **Evidence:** `06-test1-public-http-200.png` and `07-test1-public-page.png`.

## Test 2: Unauthenticated Admin Access

- **Purpose:** Confirm that the protected service denies access when credentials are not supplied.
- **Method:** Requested `http://localhost:8080/admin/` without authentication.
- **Expected result:** HTTP 401 Unauthorized.
- **Actual result:** The request returned HTTP 401.
- **Interpretation:** Access is denied by default, supporting the Zero Trust principle that network access does not automatically grant service access.
- **Evidence:** `08-test2-admin-blocked-401.png`.

## Test 3: Authenticated Admin Access

- **Purpose:** Confirm that an authorised user can access the protected service.
- **Method:** Requested `/admin/` using the valid username and entered the password securely when prompted.
- **Expected result:** HTTP 200.
- **Actual result:** The request returned HTTP 200.
- **Interpretation:** The reverse proxy correctly permits authenticated access while protecting the credentials from terminal history.
- **Evidence:** `09-test3-admin-allowed-200.png`.

## Test 4: Logging and Operational Verification

- **Purpose:** Confirm that reverse-proxy logs record protected-route activity and can help investigate problems.
- **Method:** Examined the reverse-proxy logs for `/admin/` requests.
- **Expected result:** Log entries showing blocked HTTP 401 requests and permitted HTTP 200 requests.
- **Actual result:** The logs contained both 401 and 200 responses. They also recorded an earlier password-file permission error that caused an HTTP 500 response.
- **Interpretation:** The logs verified access-control behaviour and helped identify and correct the earlier configuration problem.
- **Evidence:** `10-test4-proxy-logs-401-and-200.png`.

## Test 5: Backend Port Exposure

- **Purpose:** Confirm that users cannot bypass the reverse proxy and connect directly to backend services.
- **Method:** Inspected the Docker port bindings for the proxy, public application and admin service.
- **Expected result:** Only the proxy publishes host port 8080; both backend services publish no host ports.
- **Actual result:** The proxy published port 8080, while the public and admin services showed empty port bindings.
- **Interpretation:** All incoming application traffic must pass through the reverse proxy, reducing unnecessary service exposure.
- **Evidence:** `11-test5-backend-ports-not-published.png`.

## Supporting Network Evidence

Docker network inspection showed that the proxy and public application share `public_net`, while the proxy and protected admin service share `protected_net`. The two backend services are separated from one another.

- **Evidence:** `12-docker-network-separation.png`.
