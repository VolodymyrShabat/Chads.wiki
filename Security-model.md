# Threat Modeling summary
## Thread Model Diagram
![image](https://user-images.githubusercontent.com/57983869/208998116-980370ff-c612-4836-b46a-056a45e7c84f.png)

Interaction: HTTPS 

![image](https://user-images.githubusercontent.com/57983869/208998797-75ffceb8-4162-41cd-a352-0e45ad401c6b.png)

1. An adversary may block access to the application or API hosted on API through a denial of service attack

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Denial of service  | An adversary may block access to the React APIthrough a denial of service attack. | Technology | High |

2.  An adversary can gain sensitive information about user

| Category  | Description | Control category | Effort |
| ------------- | ------------- | ------------- |-------------|
| Brute force attack  | Attacker force of a countinius amount of authentication forms to steal an account. | Data | Medium|