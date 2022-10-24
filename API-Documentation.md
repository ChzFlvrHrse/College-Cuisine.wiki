API Documentation

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/` (logged out)

This page will display for sign-out/logged-out users with links to sign-in and log-in.

* `GET /`
* `GET /signup`
* `GET /login`

## `/` (logged in)

This page will display for sign-in/logged-in users with all recipes in db, a create a recipe link, category options, an about link that will display github info.

* `GET /category/:categoryId`
* `POST /recipe/new`

## `/category/:categoryId`

This page will show all the recipes associated with the category chosen and allow users to migrate to that recipes page

* `GET /category/:categoryId`

## `/recipe/:recipeId`

This page will show the recipe chosen based on its id as well as its associated ingredients and reviews.

* `GET /recipe/:recipeId`
* `PUT /recipe/:recipeId/edit`
* `DELETE /recipe/:recipeId/delete`

* `GET /recipe/:recipeId/review`
* `POST /recipe/:recipeId/review/new`
* `PUT /recipe/:recipeId/review/:reviewId/edit`
* `DELETE /recipe/:recipeId/review/:reviewId/delete`

* `POST /recipe/:recipeId/ingredient/new`
* `PUT /recipe/:recipeId/ingredient/:ingredientId/edit`
* `DELETE /recipe/:recipeId/ingredient/:ingredientId/delete`

## `/recipe/new`

This page will allow you to create a new recipe

* `POST /recipe/new`