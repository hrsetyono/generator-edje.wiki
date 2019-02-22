**TABLE OF CONTENTS**

1. [Overview](#overview)
1. [WAMP Localhost](#wamp-localhost)
1. [Visual Studio Code](#visual-studio-code)
1. [NPM Global Packages](#npm-global-packages)
1. [Debugging in Mobile](#debugging-in-mobile)
1. [Deployment](#deployment)

------

## Overview

Most of the time I'm developing WordPress project and here's my setup

- **OS**: Windows 10 64-bit
- **Editor**: [Visual Studio Code](https://code.visualstudio.com/)
- **Repository**: [Bitbucket](https://bitbucket.org)
- **PHP Server**: [Wamp 3 32-bit](http://www.wampserver.com/en/) - Only 32-bit version allows you to switch PHP version.
- **Node**: 8.11.x

## WAMP Localhost

I always set new **Virtual Host** for each of my project, usually with `.test` extension like `my-site.test`. Here's the step on how to set it up:

1. Click WAMP tray icon > Localhost. It will open a webpage.
1. In the "Tools" section, click "Add a virtual host".
1. Type in the name of the host and paste in your project root path.
1. Right-click WAMP tray icon > Tools > Restart DNS
1. Done!

## Visual Studio Code

- **Theme**: Pacific (by Henner Setyono)
- **Extensions**: Sass (by Robin Bentley), Twig (by whatwedo)

## NPM Global Packages

- `browser-sync`
- `yo` and `yeoman-generator`
- `node-sass`

## Debugging in Mobile

[Browser Sync](https://www.browsersync.io/) is a god-send for web developer. It synchronize your actions like scrolling and button-click on multiple devices including your Android, iPhone, iPad, etc.

First, you need to grant **permission** in WAMP:

1. Go to "C:\wamp64\bin\apache\apache2.4.17\conf\extra" and open **httpd-vhosts.conf**.
1. Look for the virtual host that you want to access and change `Require local` to `Require all granted`.
1. Restart your WAMP and toggle your comp's WiFi.

Next, follow these installation guide:

1. Install it with `npm install -g browser-sync`.
1. Open "package.json" (inside our template) and edit `remote-debug` script with your Virtual Host name.
1. Run it with `npm run remote-debug`. IP address will be shown for you to type in your phone / tablet.
1. Now your action is synchronized between device. Except refresh...

Sometimes you'll get "Page can't be accessed" error on your external device. Try disabling your anti virus or toggling your comp's WiFi.

## Deployment

I uses Bitbucket Pipeline which automate a FTP upload whenever I commit my repository. I know FTP [isn't the sexiest way](https://css-tricks.com/deploying-bitbucket-wordpress/), but it's the simplest way.

Here's how to setup the pipeline to do this:

1. Go to **Your-repo > Pipelines**. Enable it there.
1. Go to **Your-repo > Settings > Environment Variables**. Create two new variables: FTP_USERNAME and FTP_PASSWORD, don't forget to tick "Secure" for password. Alternatively, you can set global variables by clicking your **avatar at top-right > Bitbucket Settings > Environment Variables**
1. Create new file in your repo's root named `bitbucket-pipelines.yml` with this content:  
    ```
    image: mwienk/docker-git-ftp

    pipelines:
      default:
        - step:
            script:
              - git ftp init --user $FTP_USERNAME --passwd $FTP_PASSWORD ftp://www.mydomain.com/your-project/directory
    ```

1. Customize the path where you want to upload the repo. The format is `ftp://<your-ftp-domain>/<project-dir>`. Project-dir should begin where you land. To check this, login with Filezilla.  
**EXAMPLE**: Upon connecting you landed on `/var/www/`. From there, you found your project at `/var/www/public-html/wp-content/themes/my-project`. Since it starts at `/var/www/`, exclude that. So your **project-dir** is `public-html/wp-content/themes/my-project`.

1. After your first commit, you need to change `git ftp init` to `git ftp push` so it only uploads the file that is modified.

1. That's it! You can check the log whether successful or not in your Bitbucket's repo.

Also it's important to note that Pipeline quota is limited. You can check your usage by going to **Top-right Avatar > Bitbucket Settings > Pipelines Usage**