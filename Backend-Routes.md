## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* POST / api/users - sign up
* GET / api/users - returns user information

### session
* POST / api/session - login
* DELETE / api/session - logout

### sites
* GET / api/sites - returns site index
* GET / api/site/:id - returns site
* POST / api/sites - creates a site
* PACTH / api/sites/:id - edits a site
* DELETE / api/sites/:id - removes a site

### bookings
* GET / api/bookings/ - returns a user's site bookings
* POST / api/sites/:site_id/bookings - creates a site booking for current user
* DELETE / api/bookings/:id - removes a user's site booking

### reviews
* GET / api/sites/:site_id/reviews - returns reviews for current site
* POST / api/sites/:site_id/reviews - creates a site review
* DELETE / api/sites/:site_id/reviews/:id - removes a site review

