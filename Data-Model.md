## Entities: 

* CardNames 

> * `ID(int)` - identifier of card name entity. 

> * `CardName(varchar)` – defines name of a card. 

> * `Fee(double)` - defines how much fee card have during transactions. 

* Card: 

> * `ID(int)` - identifier of card entity. 

> * `BankAccountID(int)` – pointer to an existing bank account. 

> * `CVV (varchar)` – defines secret code of a card. 

> * `TypeOfCard (varchar)` – type of a card (could be 2 possible values). 

> * `Currency (varchar)` – currency of money, that are stored in card. 

> * `ExpirationDate(date)` – expiration date of a card. 

> * `CreatedAt(date)` – date when the card was created. 

> * `CardNameId(int)` – pointer to the name of the card. 

* Deposit 

> * `ID(int)` - identifier of deposit entity. 

> * `DepositType (varchar)` – defines type of the deposit(could be 3 possible values). Used for creation of deposits. 

> * `Duration (int)` – time duration of the current deposit. Used for creation of deposits. 

> * `Amount(double)` – amount of money, user put to a deposit. Used for creation of deposits. 

> * `InterestRate(double)` – defines percentage of the deposit. Used for creation of deposits. 

> * `IsActive(bool)` – tells rather the deposit is active. 

> * `DateCreated(date)` – date of creation of the deposit. 

* BankAccount 

> * `ID(int)` - identifier of bank accountentity. 

> * `UserId(int)` – pointer to the owner of the bank account. 

> * `TransactionLimit(double)` – limit which defines, from what sum of money, transaction must be confirmed. 

* Users 

> * `ID(int)` – identifier of users. 

> * `PhoneNumber(varchar)` – phone number of users. Used for 2FA. 

> * `Email (varchar)` – defines email of users. Used for authorization and confirmation of email. 

> * `ConfirmedEmail(bool)` – defines if user has confirmed his email. Mandatory for log in. 

> * `Password (varchar)` – password that user use during login. 

> * `DateOfBirth(date)` – date of users’ birth. 

> * `SecretQuestion (varchar)` – secret question, that used for password renewal. 

> * `Username (varchar)` – unique identifier for the user (phone number alternative). 

> * `Address (varchar)` – defines address, where user lives. 

> * `AvatarPath (varchar)` – path in cloud, when the users’ avatar is located. 

> * `RegistrationDate(date)` – date, when user registered. 

> * `TwoFA(bool)` – defines if user has completed steps for 2FA.

* Totp 

> * `ID(int)` – identifier of totp entity. 

> * `PhoneNumber(varchar)` – pointer for users’ phone number. 

> * `TotpSecret (varchar)` – secret hash, used for totp algorithms authorization. 

* Transactions 

> * `ID(int)` – identifier of transactions entity. 

> * `Remittance(double)` – amount of money, that are sent during transactions. 

> * `ReceiverID(int)` – pointer to user, which receives money. 

> * `SenderID(int)` – pointer to user, which sends money. 

> * `DateOfTransaction(date)` – date when transaction happened. 

> * `Confirmed(bool)` – defines if transaction was confirmed by sender. 

> * `Message (varchar)` – defines type of transaction(transfer funds, deposit, etc). 

> * `Comment (varchar)` - optional message, that sender can create.
## ER Diagram
![image](https://user-images.githubusercontent.com/57983869/208984058-85469745-d433-4077-92c1-d5c14f8fde1e.png)
## Data policy
* How do we use collected users' information?
> * Use cases for authentication and authorization.
> * Our system uses some information for confirmation users' identity, in order to prevent money machinations
> * Security purposes(confirmation transaction, etc).
> * We also use bank history of users when create decisions about loans.
* What kind of data our system collects?
> * User phone number, address and name in order to identify users.
> * Password, special keys in order to login or confirm actions inside system.
> * Transactions, deposits and cards info and history.
* Where users data is stored?
> * All users data is stored inside highly secured dedicated SQL server.
> * Tokens and other browser history are stored inside coockies and cache.
* How user can manipulate with his data?
> * All users can change their private data, except phone number and email address. This changes require admins support, in order to prevent scams and other possible manipulations.
* For how much time all data is saved?
>  * Mostly of users data will be saved for 5 years, but transactions history is saved for 10 years.
* Is it possible for bank to share users information with other organisations?
> * Users information are fully untouchable for other organisations, except if the police or court has an appropriate court order to obtain information of specific user.