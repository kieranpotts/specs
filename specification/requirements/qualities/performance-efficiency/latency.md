# Q2. Latency

Latency is the time between a user action and the system's response.

_State maximum acceptable latency for each class of user-facing operation,
ideally at a named percentile. Examples: The time to first byte for all web
pages MUST be under 1.5 seconds at the 95th percentile under normal load. API
responses for read operations MUST be returned within 200ms at the 99th
percentile._

For the Acme Catalog API:

- **Q2.1.** The **list products** and **search products** endpoints MUST
  return a response within 300ms at the 95th percentile under normal load.

- **Q2.2.** The **get product by ID** endpoint MUST return a response within
  100ms at the 99th percentile under normal load.

- **Q2.3.** The **reserve** and **release** endpoints MUST return a response
  within 400ms at the 95th percentile under normal load. The slightly higher
  budget reflects the write path's need to acquire a hold and persist state.

- **Q2.4.** Under peak load, latency for all endpoints MUST NOT exceed 1
  second at the 99th percentile.
