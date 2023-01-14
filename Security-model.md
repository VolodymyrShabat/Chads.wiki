# Threat Modeling summary
## Thread Model Diagram
![image](https://user-images.githubusercontent.com/57983869/209003015-15289037-6d1f-4ef4-b108-c9b02ffcf195.png)
***


* Interaction: `HTTPS` 

![image](https://user-images.githubusercontent.com/57983869/208998797-75ffceb8-4162-41cd-a352-0e45ad401c6b.png)


1. An adversary may block access to the application or API hosted on API through a denial of service attack. | [Effort: `High`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Denial of service  | An adversary may block access to the React API through a denial of service attack. | Technology | High |

2.  An adversary can gain sensitive information about user. | [Effort: `Medium`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Brute force attack  | Attacker force of a countinius amount of authentication forms to steal an account. | Data | Medium|
***


* Interaction: `browser manipulations`

![image](https://user-images.githubusercontent.com/57983869/209002492-ccc6bebe-ffdf-48be-ae04-8b7896ebc298.png)


3. An adversary can spam with registration requests. | [Effort: `High`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Denial of service | Attacker spam system with registration requests. | Technology | High |

4. An adversary can steal application code on the client side. | [Effort: `High`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Spoofing | Attacker can steal application code on the client side. | Technology | High |

5. An adversary can spam with confirming of the phone number requests. | [Effort: `High`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Denial of service | Attacker spam system with confirming of the phone number requests. | Technology | High |
***


* Interaction: `Save`

![image](https://user-images.githubusercontent.com/57983869/209003091-fb3a13b7-29d8-4512-9c42-2f3338c7adb5.png)


6. An adversary may directly connect to the DB server. | [Effort: `Medium`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Evaluation of Privilege | Attacker may directly connect to the DB server. | Data | Medium |

7. An adversary can gain unauthorized access to database due to bad protection of the network access. | [Effort: `Medium`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Evaluation of Privilege |Due to lack of restriction or firewall, access to database can be get by the attacker, which will cause unauthorized access to all data.| Data | Medium |

8. An adversary can get access to private data of users by using SQL injection. | [Effort: `High`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Evaluation of Privilege |SQL injection allows an attacker to interfere with the queries that an application makes to its database. It generally allows an attacker to view data that they are not normally able to retrieve. This might include data belonging to other users, or any other data that the application itself is able to access. In many cases, an attacker can modify or delete this data, causing persistent changes to the application's content or behavior.| Data | High |

9. An adversary may read private users information that is stored in Database server. | [Effort: `Low`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Evaluation of Privilege |An adversary may read private users information that is stored in Database server.| Data | Low |

10. An adversary can gain unauthorized access to database server due to bad CORS configuration, or its absence. | [Effort: `Low`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Spoofing | An adversary can gain unauthorized access to database server due to bad CORS configuration, or its absence. | Technology | Low |
***


* Interaction: `HTTPS`

![image](https://user-images.githubusercontent.com/57983869/209005458-30354792-66dc-4fdc-9f23-241785ee2199.png)


11. An adversary may block access to the Go API from React API through a denial of service attack. | [Effort: `Medium`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Denial of service | An adversary may block access to the Go API from React API through a denial of service attack. | Technology | Medium |

12. An adversary can steal private users data by using man-in-the-middle-attack. | [Effort: `High`]

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Spoofing | An adversary can steal private users data by using man-in-the-middle-attack. | Data | High |
***

## Migitaion plans of potentional risks
| Risk | Solution |
| ------------- | ------------- |
| Denial of service | Restrict amount of possible request for user, add auto ip blocker|
| Spoofing | Use some additional security protocols(https,ftps) and ssl non-self signed certificates|
| Code stealing | Use private repositories instead of using open sourse platforms |
| Man-in-the-middle attack | Use request and data validation on the server side |
| SQL injection | Add aditional penetration testing, do not use 3rd sides non-secure libraries |
| Account creation spamming | Allow to create account only after phone number verification |
| Account stealing | Enable 2FA during sign up, create regex rules for password |
| Unauthorized manipulation with user data | Provide access to database server only for admin users |
| Deletion of cron tasks, during server crash | Save cron tasks inside database, or inside cloud |

## TOTP Authentication
![image](https://user-images.githubusercontent.com/57983869/212462627-8fd98b48-e4b4-4929-b481-3d8648699b1e.png)


## Login Flow
![image](https://user-images.githubusercontent.com/48299203/212462658-11749c32-96a9-4516-b66f-92074d8b3c56.png)

