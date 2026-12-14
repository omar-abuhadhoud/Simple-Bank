# Simple Bank

A console bank client manager written in C++ while learning file handling, structs
and vectors. Users log in, and what each user can do in the menus depends on the
permissions they were given. Clients and users are kept in two text files.

## What it does

After logging in, the main menu has:

1. Show client list (account number, PIN, name, phone, balance)
2. Add new client
3. Delete client
4. Update client info
5. Find client by account number
6. Transactions: deposit, withdraw, and a list of all balances with the total
7. Manage users: list, add, delete, update and find users
8. Logout (back to the login screen)

Each of options 1 to 7 has its own permission. When you add a user you either give
full access or answer yes/no for each option. Choosing an option you don't have
permission for shows "Permission not granted".

Deletes, updates and transactions ask for confirmation before saving. A withdrawal
can't be more than the client's current balance. The user named `Admin` can't be
deleted.

## Data files

Both files are read from and written to the working directory. Each line is one
record, with fields separated by `#//#`:

- `Clients.txt`: `AccountNumber#//#PinCode#//#Name#//#Phone#//#Balance`
- `Users.txt`: `Username#//#Password#//#Permissions`

Permissions is `-1` for full access, otherwise the menu numbers the user can use
written as one number (for example `126` means options 1, 2 and 6). Passwords and
PINs are stored as plain text.

The repo does not include these files. To log in the first time, create `Users.txt`
with a line such as:

```
Admin#//#1234#//#-1
```

## Running it

The project was made in Visual Studio 2022. Open `Bank.sln`, build and run. It uses
Windows console commands (`cls`, `pause`), so it is meant to be run on Windows.
