# kei.flore v1.3.1

Laravel 12 + Vue 3 + MySQL.

## Build

Upload `kei.flore-v1.3.1-PUBLIC-BUILD.zip` to the repository root without renaming or extracting it, then commit to `main`. GitHub Actions imports the clean source, builds the hosting package and publishes it in Releases. The public source/SQL contains no seeded administrator password. Never upload the private installation kit, .env or database credentials.

## Download for cPanel

Open [Releases](https://github.com/gustiarland-arch/kei.flore/releases). Download `kei.flore-HOSTING-v1.3.1.zip`, `keiflore.sql` and `PANDUAN-HOSTING.txt` after a successful build. The hosting ZIP is not the GitHub-generated source ZIP. Extract it in cPanel and point the subdomain document root to the application's public directory.

Use the separate private installation kit: upload only `.setup-token.sha256` to the application root outside public; enter the code from the kit in the browser installer. Use an empty database. Do not import SQL before using the installer. The administrator is created during installation with your chosen password. If using SQL manually, follow the manual setup instructions and create the administrator separately.

Check [Actions](https://github.com/gustiarland-arch/kei.flore/actions) for status. No local Composer or npm build required.
