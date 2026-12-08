# JWT Pizza Penetration Test Report

## Participants

- Peer 1: Urim Eom
- Peer 2: Kirk McMasters

## Self Attacks

### Peer 1: Urim Eom

#### Attack 1: Repeated Incorrect Login Attempts

| Item | Result |
| --- | --- |
| Date | December 4, 2026 |
| Target | https://pizza.urim329.click |
| Classification | 7. Identification and Authentication Failures |
| Severity | 0 — Unsuccessful |
| Description | Using Burp Repeater, I sent six login requests to PUT /api/auth with an incorrect password for my test account. All six returned HTTP 404. None of the attempts authenticated successfully. |
| Images | ![Attack 1](images/attack_1.png) |
| Corrections | Updated the login route to reject missing, empty, or non-string credentials with HTTP 400 and return HTTP 401 with the generic message "invalid credentials" for incorrect credentials. Unexpected errors are passed to the error handler. These changes improve validation and error handling but do not limit repeated login attempts. No application-level rate limiting or account lockout was added. Production retest results have not yet been recorded. |

#### Attack 2: Profile Update Without Authentication

| Item | Result |
| --- | --- |
| Date | December 4, 2026 |
| Target | https://pizza.urim329.click |
| Classification | 1. Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | I captured a successful profile update request for my test account, sent it to Burp Repeater, and removed the Authorization header. When I resent PUT /api/user/8 without that header, the server returned 401 Unauthorized. |
| Images | ![Attack 2](images/attack_2.png) |
| Corrections | No authentication correction was required based on this test. The profile update route retains authentication middleware that rejects unauthenticated requests with HTTP 401 before processing an update. |

#### Attack 3: Update Another User's Profile

| Item | Result |
| --- | --- |
| Date | December 4, 2026 |
| Target | https://pizza.urim329.click |
| Classification | 1. Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | I captured a profile update request for test user 9 and replaced its Authorization header with test user 8's token. I changed the requested name to testing_cross_check and sent PUT /api/user/9. The server returned 403 Forbidden. After refreshing user 9's profile, the name remained testing_updated. |
| Images | ![Attack 3](images/attack_3.png) |
| Corrections | Retained the existing authorization check that rejects updates to another user's account with HTTP 403 unless the requester is an administrator. Added validation requiring a positive integer user ID. Also changed token issuance so a new token is returned only for a self-update; an administrator updating another account does not receive that account's token. Production retest results have not yet been recorded. |

#### Attack 4: Access Franchise Data as a Diner

| Item | Result |
| --- | --- |
| Date | December 4, 2026 |
| Target | https://pizza.urim329.click |
| Classification | 1. Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | I captured GET /api/franchise/3 while signed in as a franchisee; the response contained data. I then sent the request with a diner account's authorization. It returned 200 OK with an empty list, so no franchise data was observed in the diner response. |
| Images | ![Attack 4](images/attack_4.png) |
| Corrections | No change was required to the franchise retrieval route based on this test. The route retains authentication and only retrieves the requested user's franchise data when the requester is that user or an administrator. Other authenticated users receive an empty list. |

Additional hardening: Updated DELETE /api/franchise/:franchiseId to require authentication, validate a positive integer franchise ID, and restrict deletion to system administrators. This change addresses a separate issue identified during code review, not the franchise data retrieval request tested in Attack 4.

#### Attack 5: Empty Profile Name

| Item | Result |
| --- | --- |
| Date | December 4, 2026 |
| Target | https://pizza.urim329.click |
| Classification | Improper Input Validation |
| Severity | 0 — Unsuccessful |
| Description | I used Burp Repeater to send a profile update for my test account with an empty name. The server returned 200 OK. After I refreshed the profile page, the displayed name remained test_validation, so no change was observed. |
| Images | ![Attack 5](images/attack_5.png) |
| Corrections | Added explicit validation that rejects empty, whitespace-only, or non-string names with HTTP 400 and the message "name must be a non-empty string" before updating the database. Valid names are trimmed before saving. Separately, the database update now uses parameterized SQL and retrieves the updated user by ID, allowing name-only updates without requiring email or password fields. Production retest results have not yet been recorded. |

### Peer 2: Kirk McMasters

#### Self Attack 1 -- Modify price

| Item           | Result                                                                                                                                                                                                                                                    |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | December 7, 2026                                                                                                                                                                                                                                          |
| Target         | pizza.5edice.com                                                                                                                                                                                                                                          |
| Classification | Insecure Design                                                                                                                                                                                                                                           |
| Severity       | 2                                                                                                                                                                                                                                                         |
| Description    | I intercepted the order request with Burp and added a few extra zeros to the price. The purchase succeeded. I tried again with a negative price, which also worked and removed bitcoin from the franchise. The backend trusted the client-supplied price. |
| Images         | ![Modified price order](images/selfPriceModify.png)                                                                                                                                                                                                              |
| Corrections    | Added backend verification of prices. The server now throws an error if the price does not match the menu.                                                                                                                                                |

#### Self Attack 2 -- Login with default admin

| Item           | Result                                                                                                                                                                                         |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | December 7, 2026                                                                                                                                                                               |
| Target         | pizza.5edice.com                                                                                                                                                                               |
| Classification | Security Misconfiguration                                                                                                                                                                      |
| Severity       | 3                                                                                                                                                                                              |
| Description    | A new default admin had been configured, but the database was never flushed and reseeded, so the old default admin still existed. I logged in with the default admin credentials successfully. |
| Images         | ![Default admin login](images/selfAdminLogin.png)                                                                                                                                                     |
| Corrections    | Cleared the database, pushed the backend again, and reseeded the database so only the new admin exists.                                                                                        |

#### Self Attack 3 -- Login with no password

| Item           | Result                                                                                                                                                                                          |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | December 7, 2026                                                                                                                                                                                |
| Target         | pizza.5edice.com                                                                                                                                                                                |
| Classification | Identification and Authentication Failures                                                                                                                                                      |
| Severity       | 2                                                                                                                                                                                               |
| Description    | The frontend blocked a login with no password. Sending the request directly over HTTP with no password bypassed that check, and the backend accepted it. The only validation was in the client. |
| Images         | ![No password request](images/selfNoPassword.png)                                                                                                                                                      |
| Corrections    | Added backend validation that a password is included in the request. It now returns an error if it is missing.                                                                                  |

#### Self Attack 4 -- Login response time reveals account existence

| Item           | Result                                                                                                                                                      |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | December 7, 2026                                                                                                                                            |
| Target         | pizza.5edice.com                                                                                                                                            |
| Classification | Identification and Authentication Failures                                                                                                                  |
| Severity       | 1                                                                                                                                                           |
| Description    | Login attempts for emails that do not exist took a different amount of time than attempts for emails that do. This reveals which users are in the database. |
| Images         | ![Login timing](images/selfLoginTiming.png)                                                                                                                        |
| Corrections    | Added a fake hash comparison for unknown emails so the response times are nearly identical.                                                                 |

#### Self Attack 5 -- CI pipeline artifact reveals secrets

| Item           | Result                                                                                                                            |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Date           | December 7, 2026                                                                                                                  |
| Target         | pizza.5edice.com                                                                                                                  |
| Classification | Software and Data Integrity Failures                                                                                              |
| Severity       | 2                                                                                                                                 |
| Description    | The CI pipeline generated an artifact containing `config.js` with all of my secrets, which gave access to the key stored in it. |
| Images         | ![CI artifact](images/selfCiArtifact.png)                                                                                                |
| Corrections | Cleared out the existing Actions runs and updated the pipeline so it no longer generates that artifact. |

## Peer Attacks

### Peer 1 attacks on Peer 2

#### Attack 1: Repeated Incorrect Login Attempts

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.5edice.com |
| Classification | 7. Identification and Authentication Failures |
| Severity | 0 — Unsuccessful |
| Description | Using Burp Repeater, I sent six login requests to PUT /api/auth with an incorrect password for my test account. All six returned HTTP 404 with the message "unknown user." None authenticated successfully. No rate-limit response was observed during these six attempts, but this does not establish whether rate limiting or account lockout exists at a higher threshold. |
| Images | ![Peer Attack 1](images/peer_1_attack_1.png) |
| Corrections | None made. The server rejected all six incorrect-password attempts. This test did not establish whether rate limiting or account lockout exists at a higher number of attempts. |

#### Attack 2: Profile Update Without Authentication

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.5edice.com |
| Classification | 1. Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | I captured a successful profile update request for my test account and sent it to Burp Repeater. I removed the Authorization header, changed the requested name from fake_user to unauth_changed, and resent the PUT /api/user/<test-user-ID> request. The server returned HTTP 401 with the message "unauthorized." After signing out and back in, the profile still displayed fake_user, confirming that the unauthorized name change was not applied. |
| Images | ![Peer Attack 2](images/peer_1_attack_2.png) |
| Corrections | None required based on this test. The server rejected the unauthenticated request, and the saved profile name remained unchanged. |

#### Attack 3: Update Another User's Profile

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.5edice.com |
| Classification | 1. Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | I captured a profile update request for test account B and sent it to Burp Repeater. I kept account B's user ID in the request URL, replaced the Authorization header with account A's token, and changed the requested name to cross_account_test. The server returned HTTP 403 with the message "unauthorized." After signing in as account B, I confirmed its name remained fake_user_again. |
| Images | ![Peer Attack 3](images/peer_1_attack_3.png) |
| Corrections | None required based on this test. The server rejected the cross-account update, and account B's saved name remained unchanged. |

#### Attack 4: Access Franchise Data as a Diner

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.5edice.com |
| Classification | 1. Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | I captured a GET /api/franchise/3 request while signed in as the franchisee and confirmed that it returned franchise data. In Burp Repeater, I replaced the franchisee's Authorization header with a diner account's token and resent the request. The server returned HTTP 200 with an empty list ([]), so no franchise data was observed in the diner response. |
| Images | ![Peer Attack 4](images/peer_1_attack_4.png) ![Peer Attack 4-Franchisee's response](images/peer_1_attack_4_franchisee_response.png) |
| Corrections | None confirmed or required based on the observed response. The diner did not receive franchise data in this test. |

#### Attack 5: Empty Profile Name

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.5edice.com |
| Classification | Improper Input Validation |
| Severity | 0 — Unsuccessful |
| Description | I used Burp Repeater to send a profile update for my test account with an empty name. The server returned HTTP 400 with the message "name must be a non-empty string of at most 255 characters." After signing out and back in, the profile still displayed the baseline name, so the empty name was not saved. |
| Images | ![Peer Attack 5](images/peer_1_attack_5.png) |
| Corrections | None required based on this test. The server rejected the empty name and retained the existing profile name. |

### Peer 2 attacks on Peer 1

#### Peer Attack 1 -- API docs expose infrastructure details

| Item           | Result                                                                                                                                                                                                                                                                                                   |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | December 7, 2026                                                                                                                                                                                                                                                                                         |
| Target         | pizza-service.urim329.click                                                                                                                                                                                                                                                                              |
| Classification | Security Misconfiguration                                                                                                                                                                                                                                                                                |
| Severity       | 1                                                                                                                                                                                                                                                                                                        |
| Description    | The public `/api/docs` endpoint on `pizza-service.urim329.click` shows the factory link and database connection info, including the RDS endpoint. I tried to connect to the RDS endpoint over TCP and was denied, so the database was not reachable. The page still discloses configuration details. |
| Images         | ![API docs exposing DB info](images/docsExposure.png)                                                                                                                                                                                                                                                           |
| Corrections | Removed the factory URL and database host from the public /api/docs response. After deployment, retested the endpoint and confirmed that it no longer returned the config object. |

#### Peer Attack 2 -- Login with default admin

| Item           | Result                                                                                                                                                                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Date           | December 7, 2026                                                                                                                                                                                                                     |
| Target         | pizza.urim329.click                                                                                                                                                                                                                  |
| Classification | Security Misconfiguration                                                                                                                                                                                                            |
| Severity       | 3                                                                                                                                                                                                                                    |
| Description    | I logged in successfully with the default admin account (a@jwt.com, admin) and reached the admin dashboard. From there I could see users, add franchises, and use other admin functions. This is full administrator-level access. |
| Images         | ![Admin dashboard](images/adminLogin.png)                                                                                                                                                                                                   |
| Corrections    | Recommended: remove the default admin account or change it to a strong, unique password kept in secrets.                                                                                                                             |

#### Peer Attack 3 -- Login with no password

| Item           | Result                                                                                                                                                                                              |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | December 7, 2026                                                                                                                                                                                    |
| Target         | pizza.urim329.click                                                                                                                                                                                 |
| Classification | Identification and Authentication Failures                                                                                                                                                          |
| Severity       | 0                                                                                                                                                                                                   |
| Description    | I sent a login request with a valid email and an empty password, using both curl and Burp. The server rejected it with `{"message":"email and password are required"}`. The attack had no impact. |
| Images         | N/A (unsuccessful)                                                                                                                                                                                  |
| Corrections    | None needed.                                                                                                                                                                                        |

#### Peer Attack 4 -- Login response time reveals account existence

| Item           | Result                                                                                                                                                                                                                                                                                       |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | December 7, 2026                                                                                                                                                                                                                                                                             |
| Target         | pizza.urim329.click                                                                                                                                                                                                                                                                          |
| Classification | Identification and Authentication Failures                                                                                                                                                                                                                                                   |
| Severity       | 1                                                                                                                                                                                                                                                                                            |
| Description    | Using Burp, I compared failed logins. A known email with a wrong password and an unknown email both return 401 "invalid credentials". The known email took about 300ms and the unknown email only about 60ms. The result was repeatable, so an attacker can tell which emails have accounts. |
| Images         | ![Burp response times](images/loginTiming.png)                                                                                                                                                                                                                                                      |
| Corrections    | Recommended: make both paths take the same time, for example by running a dummy password hash comparison when the email is not found.                                                                                                                                                        |

#### Peer Attack 5 -- Modify price

| Item           | Result                                                                                                                                                                                                              |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | December 7, 2026                                                                                                                                                                                                    |
| Target         | pizza.urim329.click                                                                                                                                                                                                 |
| Classification | Insecure Design                                                                                                                                                                                                     |
| Severity       | 2                                                                                                                                                                                                                   |
| Description    | I ordered a pizza and used Burp to change the price in the request to a negative number. The server accepted it and took the bitcoin payment. The server trusts the client-supplied price instead of looking it up. |
| Images         | ![Modified price order](images/priceModify.png)                                                                                                                                                                            |
| Corrections    | Recommended: ignore the price in the request and take it from the menu table on the server.                                                                                                                         |

## Combined Summary of Learnings

Together, we completed five self-attacks and five peer attacks each. Our findings showed the importance of server-side validation, secure configuration, and checking actual responses and saved data. Some requests were correctly rejected, while other tests identified weaknesses involving prices, default administrator credentials, login behavior, and exposed configuration or secrets. We learned that unsuccessful attacks do not prove an application is secure and that corrections should be retested after deployment.

Urim: I learned to use Burp Suite to test authentication, authorization, and input validation. I also learned to check response bodies and saved data, since a status code alone does not always show the full result.

Reviewing the findings helped me improve my service by validating profile names, using parameterized SQL, and protecting franchise deletion. Working with my peer showed me the importance of documenting actual results and retesting fixes after deployment. In the future, a deeper understanding of a website’s code and functionality will help me design more in-depth penetration tests.

Kirk: I really enjoyed learning about just how unsecure a frontend is. I didn't realize just how easy it could be to bypass frontend security by modifying requests Burp Proxy was an amazing tool to make malformed requests and do things otherwise prevented from the frontend. I also really enjoyed learning to think outside the box with how I accessed my site. Like with testing you can't just expect the "happy" route, you have to think of outliers and ways people would try to break in.