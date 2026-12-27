# Baraka: online bookstore (storefront)

React + TypeScript storefront for Baraka, a small online bookstore with a **manual payment-approval** order flow: the customer places an order, uploads a payment receipt, and the shop owner approves or rejects it before the order is fulfilled.

The API and the owner's admin panel live in a separate repo: [baraka](https://github.com/CloudVisioner/baraka). This app is only the customer-facing side.

## Features

- **Home**: hero, book collections (New Arrival, Best Seller, Featured), the shop's top members, upcoming community events, and a Book of the Month card (for now the most-viewed book; a dedicated endpoint is still to be built, see the spec below)
- **Books**: search, filter by type, sort by newest, price or views, paging, and an Editor's Picks row
- **Book detail**: cover images, author, publisher, language, pages and price, and add to cart
- **Cart**: kept in the browser, so it survives a refresh; adjust quantities and check out
- **Sign up / log in** in a modal, and a member page to edit the profile and avatar
- **Orders**, in three tabs that follow the order status:
  - *Awaiting Payment Proof*: upload (or replace) the payment receipt
  - *Processing*: the owner has accepted payment; confirm when the order arrives
  - *Completed*: order history
- **Help page** with FAQ and terms
- A socket.io connection to the backend is opened for live updates (the server does not send any events yet)

The statistics strip on the home page (books in stock, readers, rating, genres) is static placeholder text, not live data.

## Stack, and why

| Piece | Why it is used |
| --- | --- |
| React 18 + TypeScript (Create React App 5) | A familiar component model; strict types keep the API response shapes in `src/lib/types` in sync with what the screens read |
| Redux Toolkit + Reselect | Each screen has its own slice (`slice.ts`) and selectors (`selector.ts`), so fetched lists such as books, orders and events are shared between components without prop drilling |
| React Context | Small global state that is not worth a slice: the logged-in member and the socket (the cart is a hook that mirrors `localStorage`) |
| React Router 5 | Plain route-per-page navigation (`/`, `/products`, `/orders`, `/member-page`, `/help-page`, `/auth`) |
| Material UI | Ready-made accessible components and a theme (`src/app/MaterialTheme`), with page-level CSS in `src/css` for the custom look |
| Axios | One service class per area (`src/app/services`) wraps every API call and sends the login cookie (`withCredentials`) |
| SweetAlert2 | Consistent success, error and confirm dialogs (`src/lib/sweetAlert.ts`) |
| socket.io-client | Matches the backend's socket.io server |
| nginx (in Docker) | The production image serves the static build and falls back to `index.html` so deep links work |

## Project structure

```
src/
  index.tsx, app/App.tsx     entry point, providers, routes
  app/screens/               one folder per page: homePage, productsPage, ordersPage, userPage, helpPage, authPage
                             each with its slice.ts + selector.ts where it holds server data
  app/components/            navbars, footer, cart (Basket), login/sign-up modal
  app/services/              API calls: Member, Product, Order, Event
  app/context/               auth/member context and socket context
  app/hooks/                 useGlobal (member + cart), useBasket (cart in localStorage)
  lib/config.ts              API address and image-path helper
  lib/types, lib/enums       shared types and status enums
  css/                       page styles
deploy/web.conf              nginx config inside the production image
Dockerfile                   build with Node, serve with nginx
```

## How it talks to the backend

- The API address comes from one setting, `REACT_APP_API_URL`. If it is not set the app uses `http://localhost:3003`.
- After login the backend sets an `accessToken` cookie. The app keeps the member's public profile in `localStorage` and drops it when the cookie is gone.
- Book images and receipts are plain files served by the backend under `/uploads`; `normalizeImagePath` turns the stored path into a full URL.

## Order flow (as the customer sees it)

```
PAUSE ──(receipt uploaded)──> PENDING ──(owner approves)──> PROCESS ──(customer confirms)──> FINISH
                                 │
                                 └──(owner rejects)──> REJECTED ──(new receipt)──> PENDING
```

- `PAUSE`: order created, waiting for a payment receipt
- `PENDING`: receipt uploaded, waiting for the owner
- `REJECTED`: receipt refused; the customer can upload another
- `PROCESS`: payment accepted, order is being prepared
- `FINISH`: the customer confirmed it arrived

## Run it locally

Needs Node 20+ and the [backend](https://github.com/CloudVisioner/baraka) running (default `http://localhost:3003`).

```bash
yarn install
yarn start        # http://localhost:3000
```

To point at a different backend, create `.env` here (it is git-ignored):

```
REACT_APP_API_URL=http://localhost:3003
```

Other commands: `yarn build` (production build into `build/`), `yarn test`.

## Build and deploy

The address of the backend is baked into the build, so it is passed when the image is built:

```bash
docker build --build-arg REACT_APP_API_URL=https://your-domain.example -t baraka-web .
```

Pushing to `master` runs [.github/workflows/publish.yml](./.github/workflows/publish.yml), which builds this image and publishes it to GitHub Container Registry (`ghcr.io/cloudvisioner/baraka-web`). The server only pulls the image and restarts it; nothing is built there. A reverse proxy in front sends API paths (`/member`, `/product`, `/order`, `/event`, `/admin`, `/uploads`, `/socket.io`) to the backend and everything else to this container.

No secrets belong in this repository or in the build: the only setting is the public API address.

## Further documentation

Design notes written for the backend side of each feature:

- [Orders](./ORDERS_BACKEND_SPECIFICATION.md) and [order status design](./CORRECT_ORDER_STATUS_DESIGN.md)
- [Events](./EVENTS_API_SPECIFICATION.md) and [events backend notes](./BACKEND_EVENTS_SPECIFICATION.md)
- [Book of the Month](./BOOK_OF_THE_MONTH_BACKEND_SPECIFICATION.md) (a proposal; not built yet)

## License

MIT, see [LIcense](./LIcense).
