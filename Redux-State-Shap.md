```
ingredient:{},
recipe: {
    categoryId, 
    created_at, 
    description, 
    id, 
    imageUrl,  
    ingredients: {
        [created_at, id, ingredient, recipeId, updated_at]
       }
    instructions,
    reviews: {
         [created_at, id, rating, recipeId, review, updated_at, userId, username]
        }
    updated_at,
    userId,
    username
},
review: {},
session: {
    user: { 
           email, 
           id, 
           recipes: {
                      [
                        categoryId, 
                        created_at, 
                        description, 
                        id, 
                        imageUrl,  
                        ingredients: {
                                      [created_at, id, ingredient, recipeId, updated_at]
                                     }
                        instructions,
                        reviews: {
                                   [created_at, id, rating, recipeId, review, updated_at, userId, username]
                                 }
                        updated_at,
                        userId,         
                        username
                     ]                         
                   },
           reviews: {
                     [created_at, id, rating, recipeId, review, updated_at, userId, username]
                   },
           username
        }
}
```