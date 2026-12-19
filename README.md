# Tiny Scholars High School

Local WordPress development environment for Tiny Scholars High School. The site runs with [DDEV](https://ddev.com/) using the WordPress project type. WordPress core and bundled themes and plugins live in the `public/` docroot.

## Layout

```
.
├── .ddev/
│   └── config.yaml      # DDEV project configuration
├── .gitignore
└── public/              # WordPress document root
    ├── wp-admin/
    ├── wp-includes/
    ├── wp-content/
    │   ├── plugins/     # Akismet and Hello Dolly
    │   └── themes/      # Twenty Twenty-Three, Twenty Twenty-Four, Twenty Twenty-Five
    ├── readme.html      # WordPress core readme (not this project README)
    └── wp-config-sample.php
```

`public/readme.html` is the standard WordPress core file. It describes WordPress itself, not this repository.

## Stack

Values below come from `.ddev/config.yaml` and the WordPress files in `public/`:

| Component | Value |
| --- | --- |
| DDEV project name | `tinyscholarshighschool` |
| DDEV project type | `wordpress` |
| Document root | `public` |
| PHP | 8.4 |
| Web server | nginx-fpm |
| Database | MariaDB 11.8 |
| WordPress | 6.9.4 |
| Themes | Twenty Twenty-Three 1.6, Twenty Twenty-Four 1.4, Twenty Twenty-Five 1.4 |
| Plugins | Akismet 5.6, Hello Dolly 1.7.2 |

Xdebug is disabled in the committed DDEV config.

## Local setup

Install [DDEV](https://ddev.readthedocs.io/en/stable/users/install/ddev-installation/) and a supported Docker provider, then start the project from the repository root:

```bash
git clone https://github.com/rohan1k/tinyscholarshighschool.git
cd tinyscholarshighschool
ddev start
```

DDEV serves the site at:

- https://tinyscholarshighschool.ddev.site
- http://tinyscholarshighschool.ddev.site

Useful commands:

```bash
ddev launch    # open the site in a browser
ddev stop      # stop the containers
ddev describe  # show project URLs and service status
```

DDEV's WordPress project type can manage local settings files when the project starts. Those generated files stay local.

## What this repository does not include

`.gitignore` keeps the following out of version control:

- `public/wp-config.php` and `public/wp-config-ddev.php` (local WordPress credentials and salts)
- `.ddev/.env` and `.ddev/config.*.yaml` (local DDEV overrides)
- `public/wp-content/uploads/` (media library files)

The repository also has no database dump. After a fresh clone, `ddev start` brings up PHP and MariaDB, but WordPress still needs a local database and `wp-config.php` (or DDEV-managed settings) before the site can run. Import a database and uploads from your own local copy if you have them; this repo does not ship those files.

Do not commit credentials, passwords, database connection details, or API keys.
