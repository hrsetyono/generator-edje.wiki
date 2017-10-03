# Edje Generator

Template generator for [Edje framework](https://github.com/hrsetyono/edje), powered by Yeoman.

Available templates are:

- HTML
- [WordPress](https://github.com/hrsetyono/generator-edje/wiki/WordPress) (comes with full WP installation)
- [WooCommerce](https://github.com/hrsetyono/generator-edje/wiki/WooCommerce) (comes with full WP installation)
- [Email](https://github.com/hrsetyono/generator-edje/wiki/Email)


## Installation

1. Install [Node JS v5.4.1](https://github.com/hrsetyono/edje/wiki#installation).

1. There are 4 global packages required. Run these commands below one by one.

    ```
    npm install -g node-sass@3.4.2
    npm install -g edje
    npm install -g yo
    npm install -g generator-edje
    ```

1. If you are on Windows, add **NODE_PATH** to your System Variable and set it to **%AppData%/npm/node_modules**.

1. Test whether it's successfully installed by running the command `npm`. If not found, try restarting your PC and double-check your `NODE_PATH`. If still doesn't work, run these [4 commands](http://stackoverflow.com/a/9588052/1318622) one by one.


## Getting Started

1. Create your project directory.
2. Open command prompt inside the directory (Read below for guide).
3. Type in `yo edje` and select the template you need.
4. Done! Our template should now be in your project directory.

The Sass files in our template are compiled using [Edje](https://github.com/hrsetyono/edje), a lightweight framework.

## Opening Terminal inside Directory

**Windows**: SHIFT + Right-click the directory > Open command here.

**Mac**: System Preferences > Keyboard > Shortcuts > Services. Find "New Terminal at Folder" and tick the box. Now whenever you right-click a directory, it will have that option.
