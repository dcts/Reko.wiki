### [google docs file here](https://docs.google.com/spreadsheets/d/1pQbEEHioawCtUy-ZAnp3M2GsWHsMP8llgJubb7AfT5c/edit#gid=0) <br>
### [google docs backup here](https://docs.google.com/spreadsheets/d/1CPxeAPyp2E1a8hLXIzYPf2A0EGoOskJh6meEZ4e9_C0/edit#gid=0)


# Public Routes
|prefix|verb|URI|controller|description|
|---|---|---|---|---|
|root|GET|/|pages #home|Sign in (if you are already a user) OR sign up for beta (just leaving your email address)|
|root|POST|/|pages #home|Sign in (if you are already a user) OR sign up for beta (just leaving your email address)|
|new _beta _registration|GET|/betas/ sign_up|betas #new|Needs a valid passed as query param, otherwise redirecting to landing page (token stored in .EVN file)|


# User Routes
|prefix|verb|URI|controller|description|
|---|---|---|---|---|
|root|GET|/|pages#home|description|
|prefix|verb|URI|controller|description|

# Admin Routes
|verb|URI|controller|description|
|---|---|---|---|
|GET|/admins|admins #home|Reko Backend Controlpanel|
|GET|/admins /users|admins #users|lists all users|
|GET|/admins /users /:id|admins #user|lists all rekos of a specific user|
|GET|/admins /rekos|admins #rekos|lists all rekos|
|GET|/admins /recommendables|admins #recommendables|lists all recommendables in our database: Movies / Documentaries, (Series, Audiobooks, Podcasts)|
|GET|/admins /preferences|admins #preferences|lists all preferences|
|GET|/admins /beta_applicants|admins #beta_applicants|lists all beta applicants (email list)|
