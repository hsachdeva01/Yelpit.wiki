# Backend Routes

## HTML
* ``` GET / StaticPagesController#root ```

## API Endpoints

### ```Users ```
* ``` GET /api/users ``` - 
* ``` POST /api/users ``` - sign up

### ```Session ```
* ``` POST /api/session ``` - log in
* ``` DELETE /api/session ``` - log out

### ```Businesses ```
* ``` GET /api/businesses ``` - returns the businesses
* ``` GET /api/businesses/:id ``` - returns the business's info page

### ```Reviews ```
* ``` GET /api/reviews ``` - returns reviews
* ``` GET /api/reviews/:id ``` - returns the review
* ``` POST /api/reviews ``` - creates a review
* ``` PATCH /api/reviews/:id ``` - edit a review
* ``` DELETE /api/reviews/:id ``` - deletes the review