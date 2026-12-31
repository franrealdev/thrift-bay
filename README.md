# ThriftBay

A marketplace web app for buying and selling second-hand clothes, built by a team of four with React, FastAPI, PostgreSQL and Stripe. I acted as the team's project manager and worked as a full-stack developer.

**Status:** a finished Hack Reactor team project, built from September to November 2023. The original site is no longer online. You can [run it on your computer](#run-it-on-your-computer) with Docker.

## The problem

Big marketplaces sell everything, so affordable used clothes are easy to miss. ThriftBay sells only clothes, with the details that matter for them: photo, size, color, category and price.

## What it does

- **Browse and search:** see every listing, or search by item, category or seller.
- **Sell:** list an item with a photo, size, color, category and price.
- **Buy:** enter a shipping address, then go to Stripe's checkout page. It uses Stripe's test mode, so no real money moves.
- **Accounts:** sign up and log in, see your own listings and which have sold, and write reviews.

## My role

**Project manager.** I turned the project requirements into work the team could pick up:

- Wrote the GitLab issues, with acceptance criteria and a definition of done.
- Split big features into epics and smaller issues, then labeled them and set priorities with the team.
- Brought the issues to sprint planning and kept the backlog organized as the work changed.

My [project journal](journals/francisco_real.md) from September 24 to 29, 2023 shows how I set this up.

**Full-stack developer.** About a third of the team's commits are mine (41 of 131, not counting merges). My main parts:

- **Login and accounts:** the [users API](api/routers/users.py) and [JWT authentication](api/authenticator.py)
- **Front-end foundation:** the React setup, [navigation bar](ghi/src/components/Navbar.js) and [login state](ghi/src/store/authApi.js) in Redux
- **Selling and search:** photo upload on the [new listing form](ghi/src/components/form/createProductForm.js), and the [search bar](ghi/src/components/bar/index.jsx)
- **Payments:** the [Stripe checkout session](api/routers/stripe.py)
- **Local setup:** added PostgreSQL and the environment settings to the template's [Docker Compose](docker-compose.yaml) file

## How it works

```mermaid
flowchart LR
    B[Browser] --> R[React app<br/>Redux Toolkit, Tailwind]
    R -->|JSON, JWT login| A[FastAPI]
    A -->|SQL| P[(PostgreSQL)]
    A -->|create checkout session| S[Stripe]
    R -->|redirect to pay| S
```

| Part | Where |
|---|---|
| Tables | [`api/migrations`](api/migrations/001_create_tables.py): users, categories, products, checkout, reviews |
| Database queries | [`api/queries`](api/queries) |
| API endpoints | [`api/routers`](api/routers) |
| Pages and components | [`ghi/src`](ghi/src) |

## Key decisions

- **Stripe's own checkout page.** Card details are typed on Stripe's site and never reach our server. The tradeoff is that the buyer leaves our site to pay.
- **Plain SQL instead of an ORM.** Each table has one [query file](api/queries), so it's easy to see what runs. The tradeoff is more code to write by hand.
- **RTK Query for most API calls.** The [store files](ghi/src/store) handle loading and caching, so pages don't repeat that code. A few calls still go to the API directly: the search bar, the sold update, deleting a listing and the Stripe checkout form.
- **Search waits half a second.** It runs when you [stop typing](ghi/src/components/bar/debounceHook.jsx), not on every key, which means fewer requests.

## Tests and CI

- [API tests](api/tests) with pytest cover creating a category, creating a product, and listing categories and users. They use stand-ins for the database queries.
- [GitLab CI](.gitlab-ci.yml) ran the linter and the tests, then built the API image and published the front end.

## Run it on your computer

You need [Docker](https://docs.docker.com/get-docker/).

1. Get the code:

   ```bash
   git clone https://github.com/franrealdev/thrift-bay.git
   cd thrift-bay
   ```

2. Copy the example settings. They work as they are on your own computer:

   ```bash
   cp .env.example .env
   ```

3. Start everything:

   ```bash
   docker compose up --build
   ```

4. Open the app at http://localhost:3000 and the API docs at http://localhost:8000/docs. The first start takes a few minutes.

The project is from 2023 and not every package version is pinned, so a new build may need older versions of some packages or of Node.

Paying needs your own Stripe test key and a price from the same Stripe account, set in [`api/routers/stripe.py`](api/routers/stripe.py). Without them, Checkout ends on an error after the item is already marked sold.

## What I'd do next

1. **Charge the item's real price.** Checkout uses one fixed test price for every item.
2. **Mark items sold only after payment.** Today an item is marked sold just before the buyer reaches Stripe, so a canceled payment still shows as sold. A Stripe webhook would fix that.
3. **Check who owns what, and show less.** Any logged-in user can edit or delete any listing and read every order's shipping address. Deleting an account and listing users with their emails need no login. The API should take the user from the login token and return only what each page needs.
4. **Store photos as files.** Each photo is saved inside its database row now, so loading the listings loads every full image too.
5. **Put a demo back online.**

## Team

- **Francisco Real:** project management, login API, front-end setup, navigation bar, photo upload, search, Stripe
- **Joshua Ola:** database tables, categories and reviews APIs, product detail and checkout pages, CI and deployment
- **Peter Kim:** profile, login and reviews pages, products and checkout APIs, users test
- **Wyatt Sanchez:** first listing form and navigation bar, list-checkouts endpoint, list-categories test

Built at [Hack Reactor](https://www.hackreactor.com/), starting from its project template.
