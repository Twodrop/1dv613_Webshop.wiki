## Traceability

Test cases are derived from requirements:

```
FR-1 User Accounts & Authentication 
       ├─ TC1.1 Successful registration
       ├─ TC1.2 Duplicate email rejected
       ├─ TC1.3 Short password rejected
       ├─ TC1.4 Successful login
       ├─ TC1.5 Failed login
```

A user flow describes *what the user does*. A requirement formalises *what the system must support*. A test case verifies *that it actually works* with specific input and expected output.

---

## Test plan

*Brief description of your testing strategy - what will be tested, how, and with what tools.*

| Aspect | Description |
|---|---|
| Testing tools | Browser |
| Automated testing | No |
| Manual testing | Yes |
| Untested parts | None |

## Test suites

Coverage matrix - which requirements does each test cover?

| Test | FR-1 | FR-2 | FR-3 |
|---|---|---|---|
| TC1.1 | ✓ | | |
| TC1.2 | ✓ | | |
| TC1.3 | ✓ | | |
| TC1.4 | ✓ | | |
| TC1.5 | ✓ | | |
| **Coverage** | 3 cases | | |

## Test cases

### TC1.1 Successful registration

**Requirement:** FR-1  
**Precondition:** No account exists for `testuser@example.com`. App is running and the registration page is open.

#### Steps
1. Enter `testuser@example.com` in the email field
2. Enter `Secret123` in the password field
3. Click **Register**

#### Expected result
- User is redirected to the application
- A success message is shown
- The user can now log in with the same credentials

---

### TC1.2 Registration blocked - duplicate email

**Requirement:** FR-1  
**Precondition:** An account for `testuser@example.com` already exists.

#### Steps
1. Enter `testuser@example.com` in the email field
2. Enter `Secret123` in the password field
3. Enter `Robin` in the first name field
4. Enter `Helander` in the last name field
5. Click **Register**

#### Expected result
- Registration is rejected
- An error message indicates the email is already in use
- No new account is created

---

### TC1.3 Registration blocked - password too short

**Requirement:** FR-1  
**Precondition:** No account exists for `testuser@example.com`.

#### Steps
1. Enter `testuser@example.com` in the email field
2. Enter `abc` in the password field
3. Click **Register**

#### Expected result
- Registration is rejected
- An error message states the password must be at least 8 characters

---

### TC1.4 Successful login

**Requirement:** FR-1  
**Precondition:** An account for testuser@example.com with password Secret123 already exists. App is running and the login page is open.

#### Steps
1. Enter testuser@example.com in the email field
2. Enter Secret123 in the password field
3. Click **Login**

#### Expected result
- User is redirected to the home page
- A success welcome message is shown that includes the users first name
- Login and Register links are gone and are replaced with a Logout link

---

### TC1.5 Failed login — wrong password

**Requirement:** FR-1  
**Precondition:** An account for testuser@example.com exists. App is running and the login page is open.

#### Steps
1. Enter testuser@example.com in the email field
2. Enter WrongPass1 in the password field
3. Click **Login**

#### Expected result
- Login is rejected
- An error message indicates the credentials are invalid