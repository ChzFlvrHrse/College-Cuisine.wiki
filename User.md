Edit mode: 
Markdown
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
 When I'm on the /signup page:
 * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's images.
* When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
 When I'm on the login page:
   * I would like to be able to enter my email and password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the log-in form so that I can seamlessly access the site's functionality.
* When I enter invalid data on the log-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries so that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on the login page to allow me to visit the site as a guest without signing up or logging in.
* When I'm on the login page:
   * I can click on a Demo User button to log me in and allow me access as a normal user.
     * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged-in user, I want to log out via an easy-to-find log-out button on the dropdown menu in the nav bar.
* While on any page of the site:
   * I can log out of my account and be redirected to a splash page showing all Recipes so that I can easily log out to keep my information secure.

### When I'm on the / page:
* I can view all recently uploaded recipes as well as their respective ratings
* Clicking on a recipe will take you to its details page
* As a logged-in user I want to be able to view specific recipes and the associated reviews
* As a logged-in user and owner of a recipe I want to be able to edit and delete my recipe as well as edit and delete my ingredients

### When I'm on the /:recipeId page:
* I can write a review and leave a rating via a 5 star system
* I can see the associated ingredients with the recipe

### Updating Recipe when on /:recipeId:
* As a logged-in user, I want to be able to edit my recipe by clicking an Edit button associated with the recipe on the recipe details page.

### Delete Recipe when on /:recipeId:
* As a logged-in user, I want to be able to delete my recipe by clicking a Delete button associated with the recipe on the recipe details page.

### Create a Review on /:recipeId/review/new:
* As a logged-in user, I want to be able to write a review and leave a star rating.

### Update a Review on /:recipeId/review/:reviewId/edit:
* As a logged-in user, I want to be able to update a review that I have written.

### Delete a Review on /:recipeId/review/:reviewId/delete:
* As a logged-in user, I want to be able to delete a review that I have written

### Create an Ingredient:
* As a logged-in user, I want to be able to add ingredients to my recipes when I create them

### Update an Ingredient on /:recipeId/ingredient/:ingredientId/edit:
* As a logged-in user, if I own the recipe I want to be able to click a button and edit an ingredient

### Delete an Ingredient on /:recipeId/ingredient/:ingredientId/delete:
* As a logged-in user, if I own the recipe I want to be able to click a button and delete an ingredient
