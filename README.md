# Selene Printing Studio website

An online shop for a printing studio. Customers order printed products such as stickers, notebooks and business cards, and the studio manages products, orders and messages from an admin area.

It was built for the Software Engineering course at the University of Santo Tomas in 2023 and 2024.

## What it does

**For customers**

- Sign up with email confirmation, and reset a forgotten password by email.
- Browse products, choose a size, and add a description and an image for a custom order.
- Check out from a cart, upload proof of payment, and follow the order's status.
- Message the studio, and leave ratings and feedback on products.

**For the studio**

- Add, edit and hide products.
- Update order and payment status, and reply to customers.
- See sales charts, and download orders and sales as Excel files.

## My part

I'm [Zyke Victoria](https://zrvictoria.com). I was a project developer and the QA tester: I worked on development and tested the site.

## Built with

C#, ASP.NET Core 6 (MVC), ASP.NET Core Identity, Entity Framework Core and PostgreSQL.

## Configuration

Passwords are not stored in this repository. Set these environment variables before running the site:

| Variable | What it is |
| --- | --- |
| `ConnectionStrings__DefaultConnection` | PostgreSQL connection string |
| `SmtpSettings__Username` | Gmail address the site sends email from |
| `SmtpSettings__Password` | App password for that Gmail address |
| `SEED_ADMIN_EMAIL` | Email the admin signs in with, used when the database is first created |
| `SEED_ADMIN_PASSWORD` | Password for the admin account, used when the database is first created |
