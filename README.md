# kei.flore v1.3.1

Laravel 12 + Vue 3 + MySQL.

## One-time source import

1. Set this repository to **Private** before uploading any client source or SQL.
2. Upload `kei.flore-v1.3.1-CLOUD-BUILD.zip` to the repository root without renaming or extracting it, then commit to `main`.
3. The workflow imports the clean source into the repository, builds on GitHub, checks the hosting ZIP, and publishes the resulting files in Releases. If needed, run the workflow manually from Actions.

## Download for cPanel

Open [Releases](https://github.com/gustiarland-arch/kei.flore/releases). Only a successful build produces the hosting ZIP. Download `kei.flore-HOSTING-v1.3.1.zip`, `keiflore.sql`, `KODE-INSTALASI.txt` and `PANDUAN-HOSTING.txt`. Keep the installation code private. Do not use GitHub's automatic Source code ZIP for cPanel.

Upload only the HOSTING ZIP to cPanel, extract it, and set the subdomain Document Root to the extracted Laravel `public/` folder. Use the browser setup on an empty database, or follow the included existing-database instructions. Do not import SQL and run the fresh installer on the same database.

If a release is unavailable, check [Actions](https://github.com/gustiarland-arch/kei.flore/actions) for logs and artifacts. No local Composer or npm build is required.
