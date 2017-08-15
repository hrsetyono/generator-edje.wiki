I have been recommending [Webfaction Hosting](https://www.webfaction.com/) to my friends and clients over the past 5 years. The first thing that attracts me is how it support all languages like Ruby, Python, NodeJS, etc. 

Recently I found out about free SSL to make your site into HTTPS. Here's how you do it in Webfaction:

## SETUP - Only once

1. Connect to Webfaction via SSH (if you're on Windows and don't know how, [click here](#SSH-on-Windows))

    ```
    ssh username@web123.webfaction.com

    Then enter your password
    ```

1. Run this command to install required plugin:

    ```
    GEM_HOME=$HOME/.letsencrypt_webfaction/gems RUBYLIB=$GEM_HOME/lib gem2.2 install letsencrypt_webfaction
    ```

1. Connect via FTP, go to **/home/username** directory and add the code below to **.bash_profile**.

    ```
    function letsencrypt_webfaction {
      PATH=$PATH:$GEM_HOME/bin GEM_HOME=$HOME/.letsencrypt_webfaction/gems RUBYLIB=$GEM_HOME/lib ruby2.2 $HOME/.letsencrypt_webfaction/gems/bin/letsencrypt_webfaction $*
    }
    ```

1. Apply that function by running this command:
   
   ```
   source $HOME/.bash_profile
   ```

Done, you can start getting the license.

## Getting SSL License

## SSH on Windows

There are many ways, most people like to use Putty, but I like to use Bash, here's an easy way to get Bash in Windows:

1. Install [Github Desktop](https://desktop.github.com/). Get the old version.

1. Navigate to `C:\Program Files (x86)\Git` and click git-bash.exe. You can create a shortcut to this for easier access later on.

1. Done