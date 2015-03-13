[Firefox Accounts](https://developer.mozilla.org/en-US/Firefox_Accounts) (FxA) is an identity provider developed by Mozilla.  As of 2015, it is available for Mozilla cloud services, with plans to open it to non-Mozilla services and applications.  The [public web-platform-compat service](https://browsercompat.herokuapp.com) uses FxA as a linked account provider.

FxA integration is not required for development work.  Username and password can be used for authentication, and is much easier to setup.  Also, FxA integration will require provisioning your own FxA development credentials, which, as of March 2015, requires a Mozilla email address.

Before starting FxA integration, get the project working by following the [Installation instructions](https://web-platform-compat.readthedocs.org/en/latest/installation.html).  You'll need a superuser account to log into the [Django admin](https://docs.djangoproject.com/en/1.7/ref/contrib/admin/).  You'll also want to configure your email backend, so that verification emails are delivered.

To integrate FxA as a social login provider:

1. Log into the [FxA OAuth Credential Management Dashboard](https://developer.mozilla.org/en-US/Firefox_Accounts_OAuth_Dashboard) using your @mozilla.com email.
2. Create a new OAuth Client. For the redirect URI, use the allauth FxA callback path with your development server hostname, such as:

        http://localhost:8000/accounts/fxa/login/callback/

   Save the client secret and sample configuration, preferably in a encrypted store like [1Password](https://agilebits.com/onepassword).
3. Follow the [allauth post-installation instructions](http://django-allauth.readthedocs.org/en/latest/installation.html#post-installation). When you get to the "add a Social App" step, use these values:

   - **Provider** - "Firefox Accounts"
   - **Name** - "Firefox Browser Compatibility API" or similar
   - **Client id** - ``client_id`` from the FxA credentials
   - **Secret key** - ``client_secret`` from the FxA credentials
   - **Key** - Leave blank
   - **Sites** - Choose one or more sites.  Most installs will have a single site, so clicking "Choose All" at the bottom left will do the right thing.

     ![Make your sites look like this](https://cloud.githubusercontent.com/assets/71928/6620076/a4050c7c-c89c-11e4-9b0a-32cf56da6e04.png)

   Save your changes to add the FxA provider keys.
4. Configure the environment for the Firefox Accounts development endpoints, using the ``oauth_uri`` and the ``profile_uri`` from the Credential Management Dashboard::

        export FXA_OAUTH_ENDPOINT=https://oauth-latest.dev.lcip.org/v1
        export FXA_PROFILE_ENDPOINT=https://latest.dev.lcip.org/profile/v1

Restart your server with the new environment variables (for [autoenv](https://github.com/kennethreitz/autoenv), this may require leaving and entering the directory) and you should have Firefox Accounts as an alternate social login.