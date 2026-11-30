# 📖 Documentation

The [README](https://github.com/tronyx/organizr-rust/blob/develop/README.md) tells you what this rewrite of Organizr is and how to start it. These pages have everything else. They describe the image with the tag `develop`.

New here? Read [Installation](installation), then [Reverse proxy](reverse-proxy). Coming from PHP Organizr? Start with [Moving from PHP Organizr](moving-from-php).

## 🚀 Getting started

| Page | Contents |
| --- | --- |
| [📦 Installation](installation) | Start the container, fill in the set-up wizard (database included), add your first tab, update and roll back |
| [🧳 Moving from PHP Organizr](moving-from-php) | The checklist for the move: import (in the browser from PHP's backup, or on the command line), proxy, appearance, homepage, and what works differently |
| [🚚 Importing](importing) | What the import takes from a PHP install, what it repairs, and what its report means |
| [🗄️ Choosing a database](choosing-a-database) | SQLite or PostgreSQL, how to choose in the wizard or with a variable, and how to move to PostgreSQL later |
| [📰 Release notes](release-notes) | What this version is, what works, and what's different from PHP Organizr |
| [🩺 Troubleshooting](troubleshooting) | Common problems and what to do, plus recovery: lost password, lost key, a bad update |

## 🧭 Using Organizr

| Page | Contents |
| --- | --- |
| [🏠 Homepage](homepage) | The homepage items (Plex, Sonarr, downloaders, monitors and more), their settings, and how to test them |
| [📡 Checking your services](checking-your-services) | `organizr check`: ask all your services what Organizr asks them, at once |
| [🧪 Tests of the settings](settings-tests) | The test buttons in the settings, and what their answers mean |
| [🎨 Appearance](appearance) | Layouts, themes, colors, the look each person picks, custom JavaScript and the page icons |
| [🖌️ Custom CSS](custom-css) | The CSS variables and classes to use, and how to change CSS written for PHP |
| [✉️ E-mail](email) | The SMTP server (the PHP Mailer plugin), the e-mails Organizr sends, and password recovery |
| [💾 Backups](backups) | Make, download and restore a backup, also on a schedule |

## 🔐 Logging in

| Page | Contents |
| --- | --- |
| [🎬 Plex login](plex-login) | Let the people of your Plex server log in with their Plex account |
| [🗝️ LDAP, FTP, Emby and Jellyfin login](login-services) | Check passwords against a server of yours |
| [🪪 OpenID Connect login](openid-connect) | Log in with Authentik, Keycloak, PocketID or Zitadel |
| [📱 Second factor](second-factor) | A code from an authenticator app at the login |
| [🔗 Single sign-on](single-sign-on) | Log in to Plex Web, Ombi, Overseerr, Tautulli, Petio, Komga and Jellyfin with your Organizr login |
| [🔒 Lock screen](lock-screen) | Lock your account on every device without logging out |

## 🌐 Proxies and the API

| Page | Contents |
| --- | --- |
| [🌐 Reverse proxy](reverse-proxy) | Put Organizr behind nginx, Nginx Proxy Manager, SWAG, Traefik or Caddy, trust it safely, and make tabs work |
| [🚪 Forward auth](forward-auth) | Protect your other applications with Organizr's login |
| [🧦 API SOCKS](socks) | Reach an application's API through Organizr |

## 🧩 Plugins and extensions

| Page | Contents |
| --- | --- |
| [🔖 Bookmarks](bookmark-plugin) | A page of links as colored tiles, in categories |
| [💬 Chat](chat-plugin) | A chat room for everyone on your Organizr |
| [💓 Health checks](health-checks-plugin) | Ask your services whether they answer, and tell Healthchecks the result |
| [🎟️ Invites](invites-plugin) | Give someone access to your Plex server with a code |
| [📚 Plex Libraries](plex-libraries-plugin) | See and switch the Plex libraries that each shared account sees |
| [⚡ Speed test](speed-test-plugin) | Measure the connection between a browser and Organizr |
| [✉️ E-mail](email) | The PHP Mailer plugin, for password recovery and other e-mails |
| [🧩 Extensions](extensions) | Add-ons by other authors, which run in a sandbox |

## 🔩 Running the server

| Page | Contents |
| --- | --- |
| [🔑 Secrets](secrets) | How Organizr encrypts the API keys and passwords it stores, and the key you must back up |
| [⏰ Scheduled jobs](scheduled-jobs) | The jobs Organizr runs by itself, without a cron table |
| [📜 The log](log) | Where Organizr writes its log, and how to read it |
| [🚢 Releases](releases) | The images the project publishes, and the checks each one passes |
| [🛡️ Security policy](https://github.com/tronyx/organizr-rust/blob/develop/SECURITY.md) | Supported versions, and how to report a vulnerability privately |

## 📚 Reference

| Page | Contents |
| --- | --- |
| [🔧 Configuration](configuration) | Every environment variable and command, ports, the data folder, the health check, image tags and resources |
| [↔️ Deviations](deviations) | Every place where this version answers differently from PHP Organizr, and why |
| [🖼️ Third-party assets](third-party-assets) | The pictures and icons of other projects in the image, and their licenses |
| [📜 Changelog](https://github.com/tronyx/organizr-rust/blob/develop/CHANGELOG.md) | The notable changes, newest first |

## 👷 Development

> [!NOTE]
> These pages are for contributors and the curious. You don't need them to run Organizr.

| Page | Contents |
| --- | --- |
| [🤝 Contributing](https://github.com/tronyx/organizr-rust/blob/develop/CONTRIBUTING.md) | Build, test and check a change, and send it in |
| [🏗️ Architecture](architecture) | The design of the rewrite, and the order in which it was built |
| [🔍 Audit of PHP Organizr](audit) | What PHP Organizr does, route by route, as the rewrite found it |
| [📚 Stack research](stack-research) | How the libraries of the rewrite were chosen |
| [🧹 Settings that could be removed](unused-settings) | Settings from PHP that this version stores but never reads |
