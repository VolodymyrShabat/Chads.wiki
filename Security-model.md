# Threat Modeling summary
## Thread Model Diagram
![image](https://user-images.githubusercontent.com/57983869/209003015-15289037-6d1f-4ef4-b108-c9b02ffcf195.png)

Interaction: HTTPS 

![image](https://user-images.githubusercontent.com/57983869/208998797-75ffceb8-4162-41cd-a352-0e45ad401c6b.png)

1. An adversary may block access to the application or API hosted on API through a denial of service attack

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Denial of service  | An adversary may block access to the React API through a denial of service attack. | Technology | High |

2.  An adversary can gain sensitive information about user

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Brute force attack  | Attacker force of a countinius amount of authentication forms to steal an account. | Data | Medium|

Interaction: browser manipulations

![image](https://user-images.githubusercontent.com/57983869/209002492-ccc6bebe-ffdf-48be-ae04-8b7896ebc298.png)

3. An adversary can spam with registration requests.

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Denial of service | Attacker spam system with registration requests. | Technology | High |

4. An adversary can steal application code on the client side.

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Spoofing | Attacker can steal application code on the client side. | Technology | High |

5. An adversary can spam with confirming of the phone number requests.

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Denial of service | Attacker spam system with confirming of the phone number requests. | Technology | High |

Interaction: Save

![image](https://user-images.githubusercontent.com/57983869/209003091-fb3a13b7-29d8-4512-9c42-2f3338c7adb5.png)

6. An adversary may directly connect to the DB server.

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Evaluation of Privilege | Attacker may directly connect to the DB server. | Data | Medium |

7. An adversary can gain unauthorized access to database due to bad protection of the network access.

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Evaluation of Privilege |Due to lack of restriction or firewall, access to database can be get by the attacker, which will cause unauthorized access to all data.| Data | Medium |
