# Tshopi | Frontend

Tshopi is an e-commerce storefront built with React 19, TypeScript, Vite 7, React Router and Axios. Shoppers can browse categories, view product images and videos, add items to a cart associated with a phone number, and place an order. The storefront uses **Tshopi-Back**, a separate Spring Boot REST API backed by PostgreSQL.

[Open the storefront](https://tshopi.vercel.app/)

## Run locally

Install npm and a Node.js version supported by Vite 7 (Node.js 20.19+ on the 20.x line, or 22.12+).

1. Follow the **Tshopi-Back README** to start the API at `http://localhost:8081`.
2. In this repository, switch the `API_URL` constant in each service to the local endpoint. The checked-in constants point to Railway. Each file already contains a commented local URL.

   | File | Local endpoint |
   | --- | --- |
   | `src/services/categoryService.ts` | `http://localhost:8081/api/categories` |
   | `src/services/productService.ts` | `http://localhost:8081/api/products` |
   | `src/services/cartService.ts` | `http://localhost:8081/api/cart` |
   | `src/services/orderService.ts` | `http://localhost:8081/api/orders` |

3. Install dependencies and start Vite from the repository root.

   ```bash
   npm ci
   npm run dev -- --port 5173 --strictPort
   ```

Open [http://localhost:5173](http://localhost:5173). The backend allows that exact origin. On a fresh database, add the sample product from the backend README and open [the full product catalog](http://localhost:5173/listproducts). The home page displays categories from the API.

## Routes

| Route | Purpose |
| --- | --- |
| `/` | Browse product categories |
| `/listproducts` | Browse all products |
| `/products/:category` | Browse products filtered by category slug |
| `/product/:id` | View a product and its media |
| `/order/:productId` | Place an order for one product |
| `/cart/:phone` | Review a cart, update items and check out |

## Project layout

- `src/App.tsx` defines the application routes.
- `src/components/` holds storefront pages, navigation and shared layout.
- `src/services/` contains the Axios clients for the backend.
- `src/types/` contains shared TypeScript types.

## Scripts and deployment

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run lint` | Run ESLint |
| `npm run build` | Type-check and build the storefront into `dist/` |
| `npm run preview` | Preview a production build locally |

For Vercel, use the Vite preset, `npm run build` and the `dist` output directory. Set the four service URLs to the deployed API before building. The existing `vercel.json` rewrites requests to `index.html` so React Router handles direct links and page refreshes. If the storefront uses a different domain, add its origin to the backend's `CorsConfig.java`. Local previews on port 4173 also need that origin when using the local API.
