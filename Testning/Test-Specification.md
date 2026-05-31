

## Traceability

Test cases are derived from requirements:

```
FR-1 User Accounts & Authentication 
       ├─ TC1.1 Successful registration
       ├─ TC1.2 Duplicate email rejected
       ├─ TC1.3 Short password rejected
       ├─ TC1.4 Successful login
       └─ TC1.5 Failed login
FR-2 Product Listing & Search
       ├─ TC2.1 Display all products on initial page load
       ├─ TC2.2 Search products by name
       ├─ TC2.3 Search products by category
       ├─ TC2.4 Search returns no results
       └─ TC2.5 Pagination navigation
FR-3 Product Details Page
       └─ TC3.1 TODO
FR-4 Shopping Cart
       └─ TC4.1 TODO
FR-6 Admin Dashboard
       └─ TC6.1 TODO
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

| Test  | FR-1 | FR-2 | FR-3 | FR-4 | FR-6 |
|-------|------|------|------|------|------|
| TC1.1 |   ✓  |      |      |      |      | 
| TC1.2 |   ✓  |      |      |      |      |
| TC1.3 |   ✓  |      |      |      |      |
| TC1.4 |   ✓  |      |      |      |      |
| TC1.5 |   ✓  |      |      |      |      |
| TC2.1 |      |   ✓  |      |      |      |
| TC2.2 |      |   ✓  |      |      |      |
| TC2.3 |      |   ✓  |      |      |      |
| TC2.4 |      |   ✓  |      |      |      |
| TC2.5 |      |   ✓  |      |      |      |
| TC3.1 |      |      |   ✓  |      |      |
| TC4.1 |      |      |      |   ✓  |      |
| TC6.1 |      |      |      |      |   ✓  |
| **Coverage** | 10 cases | | |

## Test cases

### TC1.1 Successful registration

**Requirement:** FR-1  
**Precondition:** No account exists for `testuser@example.com`. App is running and the registration page is open.

#### Steps
1. Enter `testuser@example.com` in the email field
2. Enter `Secret123` in the password field
3. Click **Register**

#### Expected result
- User is redirected to the home page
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

---

### TC2.1 Display all products on initial page load

**Requirement:** FR-2  
**Precondition:** App is running. Products exist in the database. User navigates to the products page.

#### Steps
1. Navigate to the products page
2. Observe the products displayed

#### Expected result
- Up to 10 products are displayed in a grid layout
- Pagination controls are shown (if more than 10 products exist)
- The current page is marked as page 1

---

### TC2.2 Search products by name

**Requirement:** FR-2  
**Precondition:** App is running. Products with name `Catan` exist in the database.

#### Steps
1. Navigate to the products page
2. Enter `caTaN` in the search field
3. Click **Search**

#### Expected result
- Only products matching the name `Catan` are displayed
- The search query appears in the search field
- Pagination updates to show the correct number of pages for the filtered results
- Product count matches the number of matching products

---

### TC2.3 Search products by category

**Requirement:** FR-2  
**Precondition:** App is running. Products with category `cardgame` exist in the database.

#### Steps
1. Navigate to the products page
2. Enter `cardgame` in the search field
3. Click **Search**

#### Expected result
- Only products matching the category `cardgame` are displayed
- The search query appears in the search field
- All displayed products belong to the searched category

---

### TC2.4 Search returns no results

**Requirement:** FR-2  
**Precondition:** App is running and the products page is open.

#### Steps
1. Enter a non-existent product name `NonExistentProduct123` in the search field
2. Click **Search**

#### Expected result
- No products are displayed
- The search field retains the search query
- Pagination controls are hidden

---

### TC2.5 Pagination navigation

**Requirement:** FR-2  
**Precondition:** App is running. More than 10 products exist in the database.

#### Steps
1. Navigate to the products page
2. Click the **Next** button to go to page 2
3. Verify the page contents change
4. Click **Previous** to return to page 1

#### Expected result
- Page 2 displays products 11-20
- The current page number is highlighted
- **Previous** and **Next** buttons are available when appropriate
- Clicking **Previous** returns to page 1 with the original products

---

### TC3.1 Product details page

**Requirement:** FR-3  
**Precondition:** App is running. A product with the slug `root` exists in the database. User navigates to the products page.

#### Steps
1. Navigate to the products page
2. Click the product card for `Root` or open `/products/root`
3. Observe the product details page

#### Expected result
- The page title is the product name
- The primary product image is shown
- The product name, price, and description are displayed
- The product category tags are shown
- An **Add to cart** button is visible

---

### TC4.1 Shopping cart

**Requirement:** FR-4  
**Precondition:** App is running. A product exists on the products page and has been added to the cart in the current browser session.

#### Steps
1. Navigate to the products page
2. Click **Add to cart** for a product
3. Navigate to the cart page
4. Observe the cart contents
5. Increase and decrease the quantity of the item
6. Remove the item from the cart

#### Expected result
- The cart page shows the added product name and price
- The quantity starts at 1
- The total price is shown when the cart is not empty
- Quantity updates change the total price
- Removing the last item shows the empty cart message

---

### TC6.1 Admin dashboard

**Requirement:** FR-6  
**Precondition:** App is running. An admin user exists and is logged in.

#### Steps
1. Navigate to the admin page
2. Observe the dashboard
3. Open the **Add New Product** modal
4. Verify that existing products are listed
5. Verify that each row has edit and delete actions

#### Expected result
- The admin dashboard is accessible to an admin user
- The product management table is shown
- The **Add New Product** button is visible
- Existing products are listed with edit, save, cancel, and delete controls
- Non-admin users are not allowed to access the page

Generated using AI, verified by a human.