# Installation for Contributors
Please follow the [modman guide](https://github.com/colinmollenhour/modman) to install the modman package manager.

Once installed, navigate to your Magento 2 application and run the `modman init` command.

1. Then, execute `modman clone git@github.com:mcspronko/liqpay-magento2.git` command.

You should see that extensions are installed into the `app/code/Pronko` directory.

2. Run `bin/magento setup:upgrade` command.

3. Create a new git branch, where you are going to work on the code changes.

You are all set for development.