# User Stories

## Sign Up

As an unregistered, unauthorized user, I want to be able to sign up for Serenity via a sign-up form.
* When I'm on the /signup page:
    * I would like to be able to enter my email, username, and password.
    * I would like Serenity to log me in upon successful completion of the sign-up form.
        * So that I can access the site's functionality
* When I enter invalid information on the sign-up form:
    * I would like Serenity to inform me of the validations I did not pass, and repopulate the form with my valid entries (except my password)
         * So that I can retry without needing to reenter any valid data.
* When I am successfully signed up:
    * I would like to be directed to Serenity's home page
        * So that I can start viewing my default account's transactions right away

## Log In

As a registered, unauthorized user, I want to be able to log in to Serenity via a log-in form.
* When I'm on the /login page:
    * I would like to be able to enter my email and password.
    * I would like Hobbetsy to log me in upon successful completion of the log-in form
        * So that I can access the site's functionality
* When I enter invalid data on the log-up form:
    * I would like Hobbetsy to inform me of the validations I did not pass, and repopulate the form with my valid entries (except my password)
        * So that I can retry without needing to reenter any valid data.
* When I am successfully logged in:
    * I would like to be directed to the product feed
        * So that I can start viewing my default account's transactions right away

## Demo User

As an unregistered, unauthorized user, I would like an easy-to-find button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the /signup or /login pages:
    * I would like to be able to click a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to enter credentials.

## Log Out

As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
* While on any page of the site:
    * I would like to click a log-out button to leave my account and be redirected to a page displaying the gate wall
        * So that I can easily leave the site and keep my information secure.
* When I am successfully logged out:
    * I would like to be directed to the gate wall
        * So that I can verify I've been logged out or, if I need to log back in, I can view my options to regain access to the site.

## Accounts

As a logged-in user I want to be able to view my accounts.
* When I'm viewing the /accounts page:
    * I would like to be able view a list of my existing accounts
As a logged-in user I want to be able to create a new account.
* When I'm viewing the /accounts page:
    * I would like to be able to click **add account** button
        * So that I can create a new account
* When I'm viewing the /accounts/:id/transactions page:
    * I would like to be able to view a list of my transactions for the selected account

## Transactions

As a logged-in user, I want to be able to upload and view my transactions.
* When I'm viewing the /accounts/:id page:
    * I would like to be able to click the **Upload** button 
        * So that I can upload a transactions file in csv format for that account
* When I'm viewing the /accounts/:id/transactions page:
    * I would like to be able to view the transactions I just uploaded and any previous transactions

## Categories
As a logged-in user, I want to be able to view my spending in each spending category
* When I'm viewing the /accounts/:id/categories page:
    * I would like to be able to view my spending in each category in percentages


# FUTURE IMPLEMENTATION
* - Search Transactions
* - New csv file uploads to recognize any overlaps and omit duplicate transactions in the same account
* - Allow user to sort transactions by category, date, amount
* - Chart format for categories