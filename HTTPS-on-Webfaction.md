I have been recommending [Webfaction Hosting](https://www.webfaction.com/) to my friends and clients over the past 5 years. The first thing that attracts me is how it support all languages like Ruby, Python, NodeJS, etc.
Recently I found out about free SSL to make your site into HTTPS. Here's how you set it in Webfaction:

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

1. Apply that function by running this command: `source $HOME/.bash_profile`

1. Create a **dummy Webfaction email** for Let's Encrypt registration. You can use any domain, doesn't have to be the one you want to put the SSL on. Then set forwarding to your main email.

1. Create a folder named **le_config** in **/home/username/**

1. Done, you can start getting the license.

## GETTING SSL LICENSE - Do this for every site

1. We assume you already have normal non-encrypted site running.

1. Create a new file **yoursite.yml** inside **/le_config** containing the config like seen below. Don't forget to change the value to fit yours.

    ```
    key_size: 4096
    # We need an ACME server to talk to, see github.com/letsencrypt/boulder
    endpoint: 'https://acme-v01.api.letsencrypt.org/'
    domains: ['yoursite.com', 'www.yoursite.com']
    public: '~/webapps/yoursite/'
    output_dir: '~/le_certs/'
    letsencrypt_account_email: 'dummy@yoursite.com'
    api_url: 'https://api.webfaction.com/'
    username: 'wf_username'
    password: 'wf_password'
    servername: ''
    cert_name: ''
    ```

1. Open SSH and run this command: `letsencrypt_webfaction --config ~/le_config/yoursite.yml`

1. Wait a few min until you can type in the command again. Then open Webfaction > Domain/Websites > SSL. If success, you will see your license there.

1. Create a new Website with the same name but appended "_ssl" like **yoursite_ssl**. Set to Encrypted and choose the license. Set the same domain name and Reuse existing application.

1. Done! now you can access your site as HTTPS. If you're using WordPress, change your site URL in Settings > General.


## SSH on Windows

There are many ways, most people like to use Putty, but I like to use Bash, here's an easy way to get Bash in Windows:

1. Install [Github Desktop](https://desktop.github.com/). Get the old version.

1. Navigate to `C:\Program Files (x86)\Git` and click git-bash.exe. You can create a shortcut to this for easier access later on.

1. Done