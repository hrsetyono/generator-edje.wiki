Most of the time I'm developing WordPress project and here's my setup:

- **OS**: Windows 10 64-bit
- **Code Editor**: [Atom](https://atom.io/)
- **PHP Server**: [Wamp 3 64-bit](http://www.wampserver.com/en/) (I might move to 32-bit because it can switch to older PHP version for testing).
- **Node**: 5.4.1 (Don't install v6.x, it's not stable)
- **Debugging**: [Browser Sync](https://www.browsersync.io/) to debug the site on multiple devices at once.

## WAMP Virtual Host

I always set new virtual host for each of my project, usually with `.dev` extension like `my-site.dev`. Here's the step on how to set it up:

1. Click WAMP tray icon > Localhost. It will open a webpage.
1. In the "Tools" section, click "Add a virtual host".
1. Type in the name of the host and paste in your project root path.
1. Right-click WAMP tray icon > Tools > Restart DNS
1. Done!

## Browser Sync

Browser Sync is a god-send for web developer. It synchronize your actions like scrolling and button-click on multiple devices including your Android, iPhone, iPad, etc.

For installation and how to run, follow the guide on their [page](https://www.browsersync.io/).

But first, you need to configure your WAMP to allow access from your other devices. Go to `C:\wamp64\bin\apache\apache2.4.17\conf\extra` and edit `httpd-vhosts.conf`. Look for the virtual host that you want to access and change `Require local` to `Require all granted`.