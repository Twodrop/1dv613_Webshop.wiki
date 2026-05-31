## System overview

This is a three-tier MVC webshop architecture: the Express server receives HTTP requests and routes them through three main modules (home, auth, and products); each route forwards requests to a corresponding controller that executes business logic; controllers query MongoDB models (User and Product schemas) to read/write data; and finally, EJS views render HTML responses back to the client with the retrieved data. Session middleware maintains user authentication state across requests.

## Diagram

*Add a diagram showing your components (frontend, backend, database, external APIs).
Use [Excalidraw](https://excalidraw.com), [draw.io](https://draw.io), or any tool - paste a screenshot or link here.*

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

*Why did you pick the tech you picked? One line per decision is enough.*

- **Why [Express+EJS]:** I found when previously working with EJS+Express that the server side aspect was interesting and not something i had worked on before, so i wanted to take this project as an opportunity to delve deeper.
- **Why [MongoDB]:** I feel that my knowledge of document based databases like MongoDB was lacking, so i choose it here to learn more. 
- **Why [deployment]:**


Written with AI assistant.