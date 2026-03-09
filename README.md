
## Next.js Internationalized Recipe Blog with Headless CMS

This project is a multi-language recipe blog built using **Next.js** and a **headless CMS (Contentful)**. The application demonstrates modern frontend architecture for content-driven websites with support for internationalization, static site generation, SEO features, and containerized deployment using Docker.

The goal of this project is to build a performant and scalable blog that can deliver recipe content in multiple languages while maintaining fast load times and good SEO practices.

The application uses **Next.js rendering strategies such as Static Site Generation (SSG)** for optimal performance and integrates with **Contentful** to fetch recipe content through APIs.

---

# Project Overview

The application allows users to browse and view recipes from a headless CMS. It supports three languages:

* English (default)
* Spanish
* French

The website includes:

* Featured recipes on the homepage
* A full recipes listing page
* Individual recipe pages with complete details
* Client-side search and filtering
* Multi-language support
* SEO optimization
* Social sharing functionality
* Dockerized deployment

Content is managed in **Contentful**, which allows recipes and other information to be stored separately from the frontend application.

---

# Tech Stack

**Frontend Framework**

* Next.js

**Language & Libraries**

* React
* next-i18next
* react-i18next
* i18next

**Headless CMS**

* Contentful

**Styling**

* Tailwind CSS

**Content Rendering**

* Contentful Rich Text Renderer

**Deployment**

* Docker
* Docker Compose

---

# Project Structure

```
recipe-blog
│
├── pages
│   ├── api
│   │   ├── health.js
│   │   └── hello.js
│   ├── recipes
│   │   ├── [slug].js
│   │   └── index.js
│   ├── blog
│   │   └── [slug].js
│   ├── sitemap.xml.js
│   ├── _app.js
│   ├── _document.js
│   └── index.js
│
├── lib
│   └── contentful.js
│
├── public
│   └── locales
│       ├── en
│       ├── es
│       └── fr
│
├── styles
│   └── globals.css
│
├── Dockerfile
├── docker-compose.yml
├── next.config.mjs
├── next-i18next.config.js
├── package.json
└── .env.example
```

---

# Headless CMS Integration

The project uses **Contentful** as the headless CMS.

The CMS stores recipe data such as:

* Recipe title
* Slug
* Description
* Ingredients
* Instructions
* Images
* Categories
* Tags
* Cooking time
* Difficulty

The Contentful API is accessed through helper functions located in:

```
/lib/contentful.js
```

These functions are used inside Next.js data fetching methods such as:

* `getStaticProps`
* `getStaticPaths`

to retrieve content from the CMS during build time.

---

# Internationalization (i18n)

The project supports **three languages**:

* English (`en`)
* Spanish (`es`)
* French (`fr`)

Internationalization is implemented using:

```
next-i18next
react-i18next
```

Configuration files:

```
next-i18next.config.js
next.config.mjs
```

Translation files are stored in:

```
public/locales
```

Structure:

```
public/locales/en/common.json
public/locales/es/common.json
public/locales/fr/common.json
```

Each file contains translations for UI elements such as search placeholders and headings.

Next.js automatically handles locale routing so pages can be accessed as:

```
/en/recipes/example
/es/recipes/example
/fr/recipes/example
```

---

# Rendering Strategy

The application uses **Static Site Generation (SSG)** for better performance and SEO.

### Homepage

The homepage (`/`) is generated using `getStaticProps` and displays **featured recipes** fetched from the CMS.

### Recipe Pages

Dynamic recipe pages are implemented using:

```
pages/recipes/[slug].js
```

These pages use:

* `getStaticPaths` to generate routes for each recipe
* `getStaticProps` to fetch recipe data

Each recipe page displays:

* Recipe title
* Ingredients
* Instructions
* Images
* Additional recipe details

---

# Recipe Listing Page

The `/recipes` page lists all available recipes.

This page includes **client-side functionality** for:

### Search

Users can search recipes by title using a text input.

### Category Filtering

Recipes can be filtered using a dropdown based on category.

Both features operate on the client side after the recipes are initially loaded.

---

# Social Sharing

Recipe pages include a **Twitter sharing button**.

The share link uses the Twitter Web Intent API:

```
https://twitter.com/intent/tweet
```

The shared link automatically includes the current recipe URL.

---

# SEO and Sitemap

The application includes SEO-friendly features.

A sitemap is generated using a Next.js route:

```
/pages/sitemap.xml.js
```

The sitemap includes:

* Homepage
* Recipe listing page
* Individual recipe pages
* URLs for all supported languages

This helps search engines discover all content across different locales.

---

# Image Optimization

Recipe images are rendered using the **Next.js Image component**.

Benefits include:

* Automatic image optimization
* Responsive loading
* Improved performance

---

# Newsletter Form

The project includes a simple newsletter form with:

* Email validation
* Error message for invalid emails
* Success message for valid submissions

This feature only implements frontend validation and does not connect to a backend service.

---

# Print Friendly Layout

Recipe pages include **print styles**.

When printing a recipe:

* Navigation
* Footer
* Comments

are hidden using CSS `@media print`.

This allows the recipe content to be printed cleanly.

---

# Docker Setup

The application is fully containerized using Docker.

### Dockerfile

The Dockerfile builds and runs the Next.js application inside a Node.js container.

It performs the following steps:

1. Installs dependencies
2. Builds the Next.js project
3. Runs the production server

---

### Docker Compose

`docker-compose.yml` defines the service used to run the application.

Service:

```
app
```

Features:

* Builds from the Dockerfile
* Maps port `3000`
* Loads environment variables
* Includes a **health check**

Health check endpoint:

```
/api/health
```

---

# Environment Variables

Environment variables are defined in:

```
.env.example
```

Example variables:

```
CMS_PROVIDER="contentful"

CONTENTFUL_SPACE_ID="your_space_id_here"
CONTENTFUL_ACCESS_TOKEN="your_delivery_api_token_here"
CONTENTFUL_PREVIEW_ACCESS_TOKEN="your_preview_token_here"
CONTENTFUL_PREVIEW_SECRET="your_preview_secret_here"

NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

These variables configure the connection to the Contentful CMS.

The `.env.local` file should be created locally but **must not be committed to the repository**.

---

# Running the Project

### 1. Clone the repository

```
git clone <repository-url>
cd recipe-blog
```

### 2. Create environment variables

Copy the example file:

```
cp .env.example .env.local
```

Fill in the Contentful credentials.

---

### 3. Run using Docker

Build and start the application:

```
docker-compose up --build
```

The application will be available at:

```
http://localhost:3000
```

---

# Health Check Endpoint

The project includes a health check API route:

```
/api/health
```

This endpoint is used by Docker to verify that the application is running correctly.

---

# Conclusion

This project demonstrates how a modern content-driven website can be built using Next.js and a headless CMS. By combining static site generation, internationalization, and containerized deployment, the application provides a scalable and performant solution for multi-language content platforms.

The architecture keeps content management separate from the frontend, making the system easier to maintain and extend in the future.
