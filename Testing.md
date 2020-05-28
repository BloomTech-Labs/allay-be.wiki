# Auth Router
Tests `/api/auth`.
## auth-router_login.spec.js
Tests `POST /api/auth/login`.
### Returns correct body
Tests that the endpoint returns a token on success.
### Return 400 if wrong credentials
Tests that the endpoint returns a 400 status code when invalid credentials are given.
## auth-router_register.spec.js
Tests `POST /api/auth/register`.
### Adds user to database and returns user
Tests that the user is successfully added to the database and that the user information is returned.
### Return 409 on duplicate
Tests that a 409 status code is returned when a user with the given email already exists.
# Company Model
Tests company database model.
## companies-model_add_company.spec.js
Tests `addCompany()`.
### Adds company
Tests that a company is properly added to the database.
## companies-model_find_all_companies.spec.js
Tests `findCompanies()`.
### Gets all companies
Tests that all companies are properly returned.
## companies-model_find_company_by_id.spec.js
Tests `findCompaniesById()`.
### Returns company when found
Tests that company is returned when one exists.
### Returns null when no company found
Tests that null is returned when company not found.
## companies-model_find_company_reviews.spec.js
Tests `findCompanyReviews()`.
### Gets company reviews
Tests that the company's reviews are returned.
## companies-model_update_company.spec.js
Tests `updateCompany()`.
### Update company
Tests that a company is successfully updated.
# Company Router
Tests `/api/companies`.
## companies-router_add_new_company.spec.js
Tests `POST /api/companies`.
### Returns correct body
Tests that the company is returned when successfully added.
## companies-router_find_all_companies.spec.js
Tests `GET /api/companies`.
### Returns correct body
Tests that all companies are returned in the body.
## companies-router_find_company_by_id.spec.js
Tests `GET /api/companies/:companyId`.
### Return correct body
Tests that the company is returned in the body.