# E-commerce Site

**A full-stack MERN storefront with Stripe checkout, JWT authentication, persisted Redux state, and a separate admin dashboard.**

![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%207-47A248?logo=mongodb&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-ESM-339933?logo=nodedotjs&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-redux--persist-764ABC?logo=redux&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-payments-635BFF?logo=stripe&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT%20%2B%20bcrypt-000000?logo=jsonwebtokens&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-5-007FFF?logo=mui&logoColor=white)
![styled-components](https://img.shields.io/badge/styled--components-5-DB7093?logo=styledcomponents&logoColor=white)

A clothing store built end to end on the MERN stack. The project has three parts: a **REST API** (Express + MongoDB), a **customer storefront** (React 18 + Redux Toolkit), and an **admin dashboard** (React + Material UI + Recharts). Shoppers browse by category, filter and sort products, pick colour, size, and quantity, and pay with Stripe. Admin-only endpoints cover catalogue management and run MongoDB aggregation pipelines for sales and signup analytics.

---

## Highlights

- **Stripe payments**: Stripe Checkout collects card, billing, and shipping details on the client, and the resulting token is charged server-side through the Stripe Node SDK (INR). The secret key never reaches the browser.
- **JWT auth in an httpOnly cookie**: passwords are hashed with bcrypt (salted, 10 rounds), a signed JWT is issued on login, and it is stored in an `httpOnly` cookie so client-side scripts cannot read it.
- **Route-level guards**: `verifyToken`, `verifyUser` (owner or admin), and `verifyAdmin` middleware attached per route, so the access policy reads straight off the route table.
- **Redux Toolkit + redux-persist**: user session and cart state survive page reloads, with `PersistGate` gating render until rehydration finishes.
- **Catalogue browsing**: category routes (`/products/:category`), colour and size filters, sort by newest or price, and a product page with variant selection and a quantity stepper.
- **Analytics endpoints**: MongoDB aggregation pipelines for monthly revenue (`/orders/income`) and monthly new-user counts over the last year (`/users/stats`).
- **Admin dashboard UI**: KPI cards, a Recharts line chart, latest-users and latest-transactions widgets, Material UI DataGrid tables for users and products, and create/edit forms.
- **Centralized error handling**: a single Express error middleware returns a consistent `{ success, status, message }` JSON shape.

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["Storefront · React 18"]
        UI[Pages: Home · ProductList · Product · Cart · Login · Register]
        RS[(Redux store<br/>user · cart<br/>redux-persist → localStorage)]
        UI <--> RS
    end

    subgraph Admin["Admin dashboard · React + MUI"]
        AD[Home KPIs · Charts · User/Product tables · Forms]
    end

    subgraph API["Express API · :8080"]
        MW[cookie-parser · CORS · JSON<br/>verifyToken / verifyUser / verifyAdmin]
        R1["/api/auth"]
        R2["/api/users"]
        R3["/api/products"]
        R4["/api/carts"]
        R5["/api/orders"]
        R6["/api/checkout"]
        MW --> R1 & R2 & R3 & R4 & R5 & R6
    end

    UI -- "axios · httpOnly JWT cookie" --> MW
    AD -. "admin endpoints" .-> MW
    R1 & R2 & R3 & R4 & R5 --> DB[(MongoDB<br/>Users · Products · Carts · Orders)]
    UI -- "card details" --> SC[Stripe Checkout]
    SC -- "token" --> UI
    R6 -- "charges.create" --> ST[Stripe API]
```

**Checkout flow:** add items to the cart (Redux) → Stripe Checkout returns a card token → `POST /api/checkout/payment` charges it server-side → redirect to `/success` → `POST /api/orders` records the order with its amount and billing address.

---

## API reference

| Resource | Endpoint | Guard |
|---|---|---|
| Auth | `POST /api/auth/register` · `POST /api/auth/login` | none |
| Products | `GET /api/products?new=true` · `?category=<c>` · `GET /api/products/find/:id` | none |
| Products | `POST` · `PUT /:id` · `DELETE /:id` | `verifyAdmin` |
| Users | `PUT /:id` · `DELETE /:id` | `verifyUser` |
| Users | `GET /` · `GET /find/:id` · `GET /stats` (monthly signups) | `verifyAdmin` |
| Carts | `POST /` | `verifyToken` |
| Carts | `PUT /:id` · `DELETE /:id` · `GET /find/:userId` | `verifyUser` |
| Carts | `GET /` | `verifyAdmin` |
| Orders | `POST /` | `verifyToken` |
| Orders | `PUT /:id` · `DELETE /:id` · `GET /find/:userId` | `verifyUser` |
| Orders | `GET /` · `GET /income` (monthly revenue) | `verifyAdmin` |
| Checkout | `POST /api/checkout/payment` | none (Stripe token) |

**Data model** (Mongoose, all with timestamps): `User` (unique username and email, hashed password, `isAdmin`), `Product` (title, description, image, categories, colours, sizes, price), `Cart` (`userId`, line items), `Order` (`userId`, line items, amount, address, `status` defaulting to `pending`).

---

## Key engineering decisions

**Server-side charging.** The browser only ever handles a single-use Stripe token. The amount is charged by the API with the secret key, which keeps credentials off the client and puts payment logic where it can be validated.

**httpOnly cookie for the JWT.** Storing the token in an `httpOnly` cookie rather than `localStorage` removes the most common XSS token-theft path. The client keeps only non-sensitive profile data in Redux.

**Composable guards.** Authorization is expressed as small middleware (`verifyToken` → `verifyUser` / `verifyAdmin`) attached per route, so the access policy is visible right in the route table.

**Aggregation in the database.** Revenue and signup trends are computed with `$match → $project → $group` pipelines inside MongoDB instead of pulling documents into Node, which keeps dashboard queries to a single round trip.

**Persisted client state.** `redux-persist` with `PersistGate` means a refresh does not empty the cart or log the user out, and the serializable-check middleware is configured to ignore persist actions.

**Three independently deployable apps.** API, storefront, and admin are separate packages, so the admin bundle (MUI v4, DataGrid, Recharts) never ships to shoppers.

---

## Quickstart

Prerequisites: Node.js 16+, a MongoDB instance (local or Atlas), and a Stripe test account.

```bash
# 1. API
cd Server
npm install
cat > .env <<'EOF'
MONGO=mongodb://localhost:27017/ecommerce
JWT=<a long random secret>
STRIPE_KEY=sk_test_...
EOF
npm start                      # http://localhost:8080

# 2. Storefront
cd ../my-app
npm install
npm start                      # http://localhost:3000

# 3. Admin dashboard
cd ../admin/youtube
npm install
npm start
```

Set your Stripe **publishable** key (`pk_test_...`) in `my-app/src/pages/Cart.js` and use [Stripe test cards](https://docs.stripe.com/testing) such as `4242 4242 4242 4242`. To create an admin, register a user and set `isAdmin: true` on their document in MongoDB.

---

## Project structure

```text
Server/                     Express REST API (ES modules)
  index.js                  App setup, Mongo connection, routers, error handler
  verifyToken.js            JWT + role/ownership middleware
  routes/                   auth · User · Product · Cart · Order · stripe
  models/                   users · product · cart · order (Mongoose)
my-app/                     Customer storefront (CRA, React 18)
  src/pages/                Home · Productlist · Product · Cart · login · register · success
  src/Components/           Navbar · Slider · Categories · Products · Newsletter · Footer
  src/redux/                cartSlice · userSlice · apiCalls · storage (persisted store)
  src/requestMethod.js      axios instances (public / authenticated)
admin/youtube/              Admin dashboard (React, Material UI, Recharts)
  src/pages/                home · userList · user · newUser · productList · product · newProduct · login
  src/components/           sidebar · topbar · chart · featuredInfo · widgetSm · widgetLg
```

---

## Roadmap

- **Connect the admin dashboard to the live API.** The dashboard UI and the admin endpoints are both built, but the tables, charts, and KPI cards currently render sample data. Next: wire `userRequest` to `/products`, `/users`, `/users/stats`, and `/orders/income`, and route the existing admin login page.
- **Order management UI** for admins (view and update order `status`) on top of the existing `PUT /api/orders/:id`.
- **Harden authorization.** Make the role and ownership checks in `verifyUser`/`verifyAdmin` run as a proper callback chain, align the JWT admin claim name with the `isAdmin` field, and send the cookie with `withCredentials` from the clients instead of a static token.
- **Move to Stripe PaymentIntents / Checkout Sessions**, replacing the legacy Charges API, with server-side price calculation from product IDs and webhook-confirmed order creation.
- **Environment-based configuration** for the API base URL and the Stripe publishable key (currently set in source), plus a configurable server port.
- **Cart editing**: wire up quantity increment and decrement and item removal in the cart (the reducer currently supports adding).
- Input validation (e.g. Zod/Joi), API tests (Jest + Supertest), and a deployed demo.
