# Self-test attack records

Records 1–4 are simulated scenarios pending confirmation. Record 5 reflects the supplied test responses. Replace the evidence notes with screenshots from your own test run.

## 1. Express configuration disclosure

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | December 7, 2026 |
| Target         | Locally hosted JWT Pizza API |
| Classification | Information Disclosure |
| Severity       | 1 |
| Description    | A diagnostic response exposes Node.js/Express configuration details that could help an attacker plan further attacks. |
| Images         | ![Express exposure](Express-exposure.png) |
| Corrections    | Disable public diagnostics and remove sensitive configuration values from responses. |

## 2. Unauthorized account access

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | December 7, 2026 |
| Target         | Locally hosted JWT Pizza API |
| Classification | Broken Authentication |
| Severity       | 3 |
| Description    | An unauthenticated test client can access an account without valid credentials. |
| Images         | ![Unauthorized user](unauthorized_user.png) |
| Corrections    | Enforce server-side authentication and authorization on every protected route. |

## 3. Pizza price tampering

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | December 7, 2026 |
| Target         | Locally hosted JWT Pizza API |
| Classification | Business Logic Manipulation |
| Severity       | 4 |
| Description    | A checkout accepts a client-supplied pizza price instead of using the trusted server-side menu price. |
| Images         | ![Changed pizza price](Changed-pizza-price.png) |
| Corrections    | Calculate prices on the server from trusted menu data and validate order contents. |

## 4. Unauthorized administrator access

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | December 7, 2026 |
| Target         | Locally hosted JWT Pizza API |
| Classification | Broken Access Control |
| Severity       | 3 |
| Description    | A standard test account can reach an administrator-only action. |
| Images         | ![Unauthorized user](unauthorized_user.png) |
| Corrections    | Check roles and permissions on the server for every administrative action. |

## 5. Altered order token rejected

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | December 7, 2026 |
| Target         | pizza-factory.cs329.click/api/order/verify |
| Classification | Token Tampering Attempt — Blocked |
| Severity       | N/A — no vulnerability demonstrated |
| Description    | The original order token returned HTTP 200 with "valid". Changing one signature character returned HTTP 403 with "invalid". The tampering attempt was blocked. |
| Images         | ![Changed order token](Changed-order-token.png) |
| Corrections    | None indicated by this test; retain signature validation. |
