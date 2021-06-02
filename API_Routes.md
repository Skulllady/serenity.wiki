# Back-End Routes

## Accounts
 - GET `/api/accounts/`                         ⇒ allows user to view all accounts belonging to them
 - POST `/api/accounts/`                        ⇒ allows user to create a new account

## Transactions
 - GET `/api/accounts/:id/transactions`         ⇒ allows user to view all transactions under the selected account
 - POST `/api/accounts/:id/`                    ⇒ allows user to upload transactions to a selected account (csv format)