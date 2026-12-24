# MaMon-Stack Starter

MariaDB, [Mortred](https://github.com/eyszu/mortred), [Nunjucks](https://github.com/mozilla/nunjucks) Stack

Needs Bun 1.4+ and MariaDB.

```sh
sudo mariadb -e "CREATE DATABASE mortred_blog; CREATE USER 'blog'@'127.0.0.1' IDENTIFIED BY 'change-me'; CREATE USER 'blog'@'localhost' IDENTIFIED BY 'change-me'; GRANT ALL ON mortred_blog.* TO 'blog'@'127.0.0.1'; GRANT ALL ON mortred_blog.* TO 'blog'@'localhost';"
cp .env.example .env
bun install
bun run db:init
bun run dev
```

Open the exact `APP_URL` (form posts from another origin are blocked).
The verification link is saved in `users.verification_link` and printed in the terminal.

Before production: send real mail (`src/mail.js`), add a "resend link" route, use HTTPS
behind nginx with `trustProxy: 'loopback'`, and remove `NODE_ENV=development`.
