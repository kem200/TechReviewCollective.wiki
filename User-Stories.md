# User Stories for Tech Review Site

## 1. Products

### Add a Product
- **As a** logged-in user, **I want** to be able to add a new tech product to the site.
- **When** I'm on the `/products/new` page:
  - I can enter the product name, description, category, and brand in a clearly laid out form.
  - I want the product to be added to the site's product list upon successfully submitting the form.
- **So that** I can contribute new products to the community for review.

### View Products
- **As a** logged-in or logged-out user, **I want** to be able to view a list of tech products.
- **When** I'm on the `/products` page:
  - I can see a list of products with their names, ratings, and a brief description.
- **So that** I can browse and select products to read or write reviews.

### Suggest Edits to a Product
- **As a** logged-in user, **I want** to be able to suggest edits to an existing product.
- **When** I'm on the product's detail page:
  - I can submit a suggestion to update the product's information.
- **So that** I can help keep the product information accurate and up-to-date.

## 2. Reviews

### Write a Review
- **As a** logged-in user, **I want** to be able to write a review for a tech product.
- **When** I'm on a product's detail page:
  - I can enter my review title, content, and rating in a clearly laid out form.
  - I want my review to be added to the product's reviews list upon successfully submitting the form.
- **So that** I can share my honest opinion about the product with the community.

### View Reviews
- **As a** logged-in or logged-out user, **I want** to be able to view reviews for a specific tech product.
- **When** I'm on the product's detail page:
  - I can see a list of all reviews associated with that product, including ratings and review content.
- **So that** I can read what other users think about the product before making my own decision.

### Edit a Review
- **As a** logged-in user, **I want** to be able to edit my existing review for a product.
- **When** I'm on the review's detail page:
  - I can update the review content or rating.
  - I want the updated review to be saved and displayed with the product's reviews.
- **So that** I can correct any mistakes or update my opinion based on further experience with the product.

### Delete a Review
- **As a** logged-in user, **I want** to be able to delete my existing review for a product.
- **When** I'm on the review's detail page:
  - I can click a "Delete" button to permanently remove my review.
- **So that** I can remove my opinion if I no longer wish it to be public.

## 3. Ratings

### Rate a Product
- **As a** logged-in user, **I want** to be able to rate a tech product without writing a full review.
- **When** I'm on a product's detail page:
  - I can select a star rating for the product.
  - I want my rating to be reflected in the product's overall rating score.
- **So that** I can quickly share my overall impression of the product with the community.

### View Product Ratings
- **As a** logged-in or logged-out user, **I want** to see the average rating of a tech product.
- **When** I'm on the product's detail page:
  - I can see the product's average rating based on user ratings.
- **So that** I can get a quick overview of how well-received the product is.

### Update a Rating
- **As a** logged-in user, **I want** to be able to update my existing rating for a product.
- **When** I'm on the product's detail page:
  - I can select a new star rating to replace my previous one.
  - I want the updated rating to be reflected in the product's overall rating score.
- **So that** I can adjust my rating if my opinion of the product changes.

### Delete a Rating
- **As a** logged-in user, **I want** to be able to delete my existing rating for a product.
- **When** I'm on the product's detail page:
  - I can click a "Delete" button to remove my rating.
- **So that** I can withdraw my rating if I no longer wish it to contribute to the product's score.

## 4. Review Images

### Upload an Image with a Review
- **As a** logged-in user, **I want** to be able to upload images along with my product review.
- **When** I'm writing a review on a product's detail page:
  - I can upload one or more images that are relevant to the review.
  - I want the images to be displayed alongside my review once it's submitted.
- **So that** I can visually support my review and make it more informative for other users.

### View Review Images
- **As a** logged-in or logged-out user, **I want** to see images associated with reviews.
- **When** I'm viewing a product's reviews:
  - I can see any images that users have uploaded with their reviews.
- **So that** I can get a visual idea of the product and how it looks or performs.

### Update Review Images
- **As a** logged-in user, **I want** to be able to update the images I've uploaded with a review.
- **When** I'm editing my review on the product's detail page:
  - I can upload new images or replace existing ones.
  - I want the updated images to be reflected in my review.
- **So that** I can keep my review content accurate and up-to-date.

### Delete Review Images
- **As a** logged-in user, **I want** to be able to delete images I've uploaded with a review.
- **When** I'm editing my review on the product's detail page:
  - I can remove any images I've previously uploaded.
- **So that** I can control the visual content associated with my review.

## 5. User Profiles

### Create a Profile
- **As a** new user, **I want** my profile to be automatically created when I sign up.
- **Upon** successful registration:
  - My profile is created with my basic information (username, email).
- **So that** I can start interacting with the site immediately.

### View Profile
- **As a** logged-in user, **I want** to view my profile to see my reviews, ratings, and other contributions.
- **When** I'm on the `/profile` page:
  - I can see my username, bio, profile picture, and a list of my reviews and ratings.
- **So that** I can manage my content and keep track of my activity on the site.

### Edit Profile
- **As a** logged-in user, **I want** to be able to update my profile information.
- **When** I'm on the `/profile/edit` page:
  - I can update my display name, bio, and profile picture.
  - I want the changes to be reflected on my profile page.
- **So that** I can keep my profile information current.

### Delete Profile
- **As a** logged-in user, **I want** to be able to delete my account and profile.
- **When** I'm on the `/profile/delete` page:
  - I can permanently delete my account, which will remove or anonymize my reviews and ratings.
- **So that** I can leave the site and remove my data if I no longer wish to be part of the community.