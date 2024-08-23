# Database Schema
<img width="533" alt="DB_Schema" src="https://github.com/user-attachments/assets/39a076bd-bc01-4f8e-b5e9-13ed50e79343">


# Backend Routes
## Users
- **GET /api/users/**
  - Returns the information for all users.

- **GET /api/users/:id**
  - Returns the information for one user.

## Sessions
- **GET /api/auth/**
  - Returns the information for the logged-in user.

- **POST /api/auth/signup**
  - Signs a new user up.

- **POST /api/auth/login**
  - Logs in a user.

- **DELETE /api/auth/**
  - Logs out a user.

## Products
- **GET /api/products/**
  - Returns the information for all products.

- **POST /api/products/**
  - Creates a new product.

- **GET /api/products/:id**
  - Returns the information for one product.

- **PUT /api/products/:id**
  - Suggests edits to the information for one product.

## Reviews
- **GET /api/products/:product_id/reviews/**
  - Returns the information for all reviews for a specific product.

- **POST /api/products/:product_id/reviews/**
  - Creates a new review for a specific product.

- **GET /api/reviews/:id**
  - Returns the information for one review.

- **PUT /api/reviews/:id**
  - Edits the information for one review.

- **DELETE /api/reviews/:id**
  - Deletes a review.

## Ratings
- **GET /api/products/:product_id/ratings/**
  - Returns the information for all ratings for a specific product.

- **POST /api/products/:product_id/ratings/**
  - Creates a new rating for a specific product.

- **GET /api/ratings/:id**
  - Returns the information for one rating.

- **PUT /api/ratings/:id**
  - Updates the information for one rating.

- **DELETE /api/ratings/:id**
  - Deletes a rating.

## Review Images
- **GET /api/reviews/:review_id/review-images/**
  - Returns the information for all review images for a specific review.

- **POST /api/reviews/:review_id/review-images/**
  - Uploads a new image for a specific review.

- **GET /api/review-images/:id**
  - Returns the information for one review image.

- **PUT /api/review-images/:id**
  - Updates the information for one review image.

- **DELETE /api/review-images/:id**
  - Deletes a review image.
## User Profiles

- **GET /api/users/:id**
  - Returns the information for one user, including their profile details.

- **GET /api/users/:id/profile**
  - Returns the profile information for a specific user, including their username, bio, profile picture, and a list of their reviews and ratings.

- **PUT /api/users/:id/profile**
  - Updates the profile information for a specific user (e.g., display name, bio, profile picture).

- **DELETE /api/users/:id/profile**
  - Deletes the user's profile, which also removes or anonymizes their reviews and ratings.