# SELENE WEBSITE
 


## Configuration

Passwords are not stored in this repository. Set these environment variables before running the site:

| Variable | What it is |
| --- | --- |
| `ConnectionStrings__DefaultConnection` | PostgreSQL connection string |
| `SmtpSettings__Username` | Gmail address the site sends email from |
| `SmtpSettings__Password` | App password for that Gmail address |
| `SEED_ADMIN_EMAIL` | Email the admin signs in with, used when the database is first created |
| `SEED_ADMIN_PASSWORD` | Password for the admin account, used when the database is first created |
