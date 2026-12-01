# Tshopi-Back | REST API

Tshopi-Back provides the product catalog, categories, carts and order processing for **Tshopi**, the separate React storefront. It uses Java 17, Spring Boot 4.0.1, Spring Web, Spring Data JPA, Hibernate and PostgreSQL. Carts are keyed by phone number. Cart checkout creates one order per cart item and clears the cart. The PayPal and Stripe classes currently log payment details for demonstration.

## Run locally

Install JDK 17 and PostgreSQL. The repository includes Maven Wrapper scripts. Create a database named `tshopi` and give your PostgreSQL user permission to create tables in it.

Set the datasource overrides in the same terminal you use to run Maven. The checked-in application properties target Railway. Use your own local credentials in the commands below.

**PowerShell**

```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:postgresql://localhost:5432/tshopi"
$env:SPRING_DATASOURCE_USERNAME = "postgres"
$env:SPRING_DATASOURCE_PASSWORD = "YOUR_LOCAL_PASSWORD"
.\mvnw.cmd spring-boot:run
```

**Bash**

```bash
export SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:5432/tshopi'
export SPRING_DATASOURCE_USERNAME='postgres'
export SPRING_DATASOURCE_PASSWORD='YOUR_LOCAL_PASSWORD'
bash ./mvnw spring-boot:run
```

The API listens on port 8081. Hibernate updates the schema on startup (`ddl-auto=update`). On a fresh database, the catalog starts empty.

### Add a sample product

With the API running, use this Bash command to create a product in your local database.

```bash
curl -X POST http://localhost:8081/api/products \
  -H 'Content-Type: application/json' \
  -d '{"name":"Demo T-shirt","category":"demo","price":25,"stockStatus":"IN_STOCK","imageUrls":[],"videoUrls":[]}'
```

Check [GET /api/products](http://localhost:8081/api/products), then follow the **Tshopi frontend README** to configure its four API clients. Open `http://localhost:5173/listproducts` to see the sample product or `http://localhost:5173/products/demo` to see products with the `demo` category value. Category cards on the storefront home page come from the separate categories endpoint.

## API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/categories` | List categories |
| GET | `/api/products` | List products |
| GET | `/api/products/{id}` | Retrieve a product |
| POST | `/api/products` | Create a product |
| DELETE | `/api/products/{id}` | Delete a product |
| GET | `/api/cart/{phone}` | Retrieve or initialize a cart |
| POST | `/api/cart/add` | Add a product to a cart |
| PUT | `/api/cart/items/{id}` | Update quantity and selected image |
| DELETE | `/api/cart/item/{itemId}` | Remove a cart item |
| POST | `/api/orders` | Create a single-product order |
| POST | `/api/orders/checkout/{phone}` | Convert cart items into orders and clear the cart |

The Java package `com.shacmuse.store` contains the application entry point, configuration and services. Its `controller`, `entity` and `repository` subpackages contain the API, persistence models and database access.

## Build and deployment

With the database settings in place, run `bash ./mvnw test` to run the test suite or `bash ./mvnw clean package` to build `target/store-0.0.1-SNAPSHOT.jar`. On Windows, use `mvnw.cmd` through the same invocation pattern as above.

For Railway, provide the PostgreSQL JDBC URL, username and password through the same three `SPRING_DATASOURCE_*` environment variables. Set `SERVER_PORT` to the port your deployment routes traffic to. The backend's `CorsConfig.java` allows `http://localhost:5173` and `https://tshopi.vercel.app`. Update the allowed origin when deploying the frontend to another domain.
