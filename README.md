# Spring Boot CRUD REST API

A basic Spring Boot application that exposes CRUD (Create, Read, Update, Delete)
REST endpoints for managing `Item` resources, backed by an in-memory H2 database.

## Tech Stack
- Java 17
- Spring Boot 3.3.0
- Spring Web (REST)
- Spring Data JPA
- H2 Database (in-memory)
- Lombok
- Maven

## Project Structure
```
src/main/java/com/example/demo
├── DemoApplication.java          # Main entry point
├── model/Item.java                # Entity / data model
├── repository/ItemRepository.java # JPA repository (data access)
├── service/ItemService.java       # Business logic
├── controller/ItemController.java # REST endpoints
└── exception/
    ├── ResourceNotFoundException.java
    └── GlobalExceptionHandler.java
src/main/resources/application.properties
```

## How to Run

### Prerequisites
- Java 17 (or higher) installed
- Maven installed (or use the included Maven wrapper if you generate one)

### Steps
1. Unzip/extract the project.
2. From the project root, run:
   ```bash
   mvn spring-boot:run
   ```
   or build and run the jar:
   ```bash
   mvn clean package
   java -jar target/demo-0.0.1-SNAPSHOT.jar
   ```
3. The app starts on **http://localhost:8080**

### H2 Database Console
Visit http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:itemdb`
- Username: `sa`
- Password: (leave blank)

## API Endpoints

Base URL: `http://localhost:8080/api/items`

| Method | Endpoint            | Description           | Request Body |
|--------|---------------------|------------------------|---------------|
| POST   | `/api/items`         | Create a new item      | Yes |
| GET    | `/api/items`         | Get all items           | No |
| GET    | `/api/items/{id}`     | Get item by ID          | No |
| PUT    | `/api/items/{id}`     | Update item by ID       | Yes |
| DELETE | `/api/items/{id}`     | Delete item by ID       | No |

### Item JSON Shape
```json
{
  "id": 1,
  "name": "Notebook",
  "description": "A4 spiral notebook",
  "price": 4.99,
  "quantity": 100
}
```
(`id` is auto-generated; omit it when creating.)

## Example Requests (cURL)

**Create an item**
```bash
curl -X POST http://localhost:8080/api/items \
  -H "Content-Type: application/json" \
  -d '{"name":"Notebook","description":"A4 spiral notebook","price":4.99,"quantity":100}'
```

**Get all items**
```bash
curl http://localhost:8080/api/items
```

**Get item by ID**
```bash
curl http://localhost:8080/api/items/1
```

**Update an item**
```bash
curl -X PUT http://localhost:8080/api/items/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Notebook","description":"Updated description","price":5.99,"quantity":80}'
```

**Delete an item**
```bash
curl -X DELETE http://localhost:8080/api/items/1
```

## Validation & Error Handling
- `name` is required (must not be blank).
- `price` and `quantity` must be zero or positive.
- Requesting a non-existent item returns a `404 Not Found` with a JSON error body.
- Validation failures return a `400 Bad Request` with field-level error messages.

## Notes / Next Steps
- Data is stored in-memory (H2) and resets on every restart. Swap to MySQL/Postgres
  by updating `application.properties` and adding the relevant driver dependency in `pom.xml`.
- Add pagination, sorting, and DTOs for larger projects.
- Add Spring Security if authentication/authorization is needed.

## Putting This on GitHub

1. Create a new repository on GitHub (e.g. `springboot-crud-api`), without a README
   (since this project already has one).
2. From inside the project folder, run:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Spring Boot CRUD REST API"
   git branch -M main
   git remote add origin https://github.com/<your-username>/springboot-crud-api.git
   git push -u origin main
   ```
3. Your code is now public on GitHub. Anyone can clone it and run it locally with
   `mvn spring-boot:run`.

## Deploying It Online (so anyone can call the API)

A GitHub repo only hosts the *code* — to let people actually call the API over the
internet, you need to deploy it to a hosting platform. This project includes a
`Dockerfile`, so it can be deployed easily on free/low-cost platforms such as
**Render**, **Railway**, or **Fly.io**.

### Example: Deploy on Render (free tier)
1. Push the code to GitHub (steps above).
2. Go to https://render.com, sign in, and click **New > Web Service**.
3. Connect your GitHub repo.
4. Render will detect the `Dockerfile` automatically. Choose:
   - **Environment**: Docker
   - **Instance type**: Free
5. Click **Create Web Service**. Render will build and deploy automatically.
6. Once live, you'll get a public URL like `https://your-app.onrender.com`.
   Your API is then reachable at `https://your-app.onrender.com/api/items`.

### Example: Deploy on Railway
1. Push the code to GitHub.
2. Go to https://railway.app, click **New Project > Deploy from GitHub repo**.
3. Select your repo — Railway detects the `Dockerfile` and builds it automatically.
4. Once deployed, Railway gives you a public URL for your API.

**Note on free tiers:** Free instances on Render/Railway often "sleep" when idle and
spin back up on the next request (causing a short delay). This is fine for demos and
portfolios but not for production traffic.

**Note on the database:** H2 in-memory resets every time the app restarts/redeploys.
For a persistent public app, switch to a hosted database (e.g. Render's free Postgres,
Railway's Postgres plugin, or Supabase) by updating `application.properties` and the
`pom.xml` dependency.
