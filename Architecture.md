## System overview

This is a three-tier MVC webshop architecture: the Express server receives HTTP requests and routes them through five main modules (home, auth, products, cart and admin); each route forwards requests to a corresponding controller that executes business logic; controllers query MongoDB models (User and Product schemas) to read/write data; and finally, EJS views render HTML responses back to the client with the retrieved data. Session middleware maintains user authentication state across requests.

## Diagram

![Untitled_Diagram.drawio.svg](uploads/f90460b006a6188f5301224ef54a2d4b/Untitled_Diagram.drawio.svg){width=900 height=474}

## MVC

| Model | View | Controller |
|---|---|---|
|User|Home|HomeController|
|Product|Products|AuthController|
| |Products/Product|ProductController|
| |User/Login|CartController|
| |User/Register|AdminController|
| |Cart||
| |Cart/Checkout||
| |Admin||

## Key decisions

- **Why [Express+EJS]:** I found when previously working with EJS+Express that the server side aspect was interesting and not something i had worked on before, so i wanted to take this project as an opportunity to delve deeper.
- **Why [MongoDB]:** I feel that my knowledge of document based databases like MongoDB was lacking, so i choose it here to learn more. 
- **Why [Nginx]:** I have previous experience with it, and it seemed appropriate for this type of application.


Written with AI assistant.