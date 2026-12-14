# Juste Un Plat

A recipe sharing website. It's the final project of my developer training (CDA, French level 6 diploma).

Users can create an account, post their recipes with a picture, and browse the recipes of other people by category or with filters (diet, season, origin, difficulty, cooking time...). The home page shows the trending recipes of the week and the most viewed ones.

<!-- screenshots
![Home](docs/home.png)
![Explore](docs/explorer.png)
-->

## Stack

- Front: Angular 20, Tailwind CSS
- Back: Node.js, Express, MongoDB (Mongoose)
- Auth: JWT with Passport, bcrypt
- Image upload with Multer

## How the back is organized

I split the API in routes, controllers, services and models. There are around 40 endpoints for auth, users and recipes.

A few things I liked doing on this project:

- the filter by total time, done with a MongoDB aggregation (prep time + cook time)
- the "trending this week" section: recipes from the last 7 days sorted by number of views
- the reference data (categories, diets, seasons...) is inserted automatically when the server starts
- on the Angular side, a guard and an HTTP interceptor to send the JWT token

There is also an admin part to change user roles and ban users.

## Run it locally

You need Node.js and MongoDB running on your machine.

```bash
# back
cd backend
npm install
cp .env.example .env    # add a JWT_SECRET
npm start               # http://localhost:3000

# front
cd ProjectCDA
npm install
npm start               # http://localhost:4200
```

## What I want to improve

The favorites page is not finished, and there are almost no tests. I would also like to move the API URL in the Angular environment files and store the images somewhere else than on the server.
