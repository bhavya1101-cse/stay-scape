# StayScape

A full stack accommodation booking platform where users can list their properties, browse stays by category or country, view each stay on a map, and leave reviews. Built with Node.js, Express, MongoDB and EJS following the MVC pattern.

**Live demo:** https://stay-scape-sk11.onrender.com/listings

> Hosted on Render's free tier, so the first load can take up to a minute while the server wakes up.

![StayScape home page](screenshots/home.png)

## Features

- **User accounts:** sign up, log in and log out with Passport.js; sessions are stored in MongoDB
- **Listings:** create, view, edit and delete stays; only the owner of a listing can edit or delete it
- **Image uploads:** listing photos are uploaded and stored on Cloudinary
- **Maps:** each listing's location is geocoded and shown on an interactive Mapbox map
- **Reviews:** logged-in users can rate a stay (1 to 5 stars) and comment; only the author can delete their review
- **Search and filters:** filter stays by category (beaches, pools, iconic cities and more) or search by country
- **Validation:** server-side validation with Joi, custom error handling and flash messages

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | EJS, ejs-mate, Bootstrap 5, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Authentication | Passport.js (passport-local), express-session, connect-mongo |
| Media and maps | Cloudinary, Multer, Mapbox |
| Validation | Joi |
| Deployment | Render |

## Project Structure

```
stay-scape/
├── controllers/   # Logic for listings, reviews and users
├── models/        # Mongoose schemas: Listing, Review, User
├── routes/        # Express routers
├── views/         # EJS templates (layouts, includes, listings, users)
├── public/        # CSS and client-side JS
├── utils/         # Async wrapper and custom error class
├── init/          # Sample data to seed the database
├── middleware.js  # Login, ownership and author checks
├── schema.js      # Joi validation schemas
├── cloudConfig.js # Cloudinary storage setup
└── app.js         # App entry point
```

## Run It Locally

1. Clone the repository and install dependencies
   ```bash
   git clone https://github.com/bhavya1101-cse/stay-scape.git
   cd stay-scape
   npm install
   ```
2. Create a `.env` file in the root folder
   ```
   ATLASDB_URL=your_mongodb_atlas_connection_string
   SECRET=any_long_random_string
   MAP_TOKEN=your_mapbox_public_token
   CLOUD_NAME=your_cloudinary_cloud_name
   CLOUD_API_KEY=your_cloudinary_api_key
   CLOUD_API_SECRET=your_cloudinary_api_secret
   ```
3. Start the server
   ```bash
   node app.js
   ```
4. Open http://localhost:8080/listings

## What I Learned

- Organising an Express app with MVC so routes, controllers and models each have one job
- Handling authentication and authorization with Passport and custom middleware
- Working with third-party services (Cloudinary uploads, Mapbox geocoding) and keeping their keys in environment variables
- Deploying a Node.js app with MongoDB Atlas on Render

## Author

**Malireddy Bhavya Sri**: [GitHub](https://github.com/bhavya1101-cse) · [LinkedIn](https://www.linkedin.com/in/bhavya-sri-8a514337b)