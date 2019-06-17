This page is all about learning to use 2FA+. Here we will discuss the different methods 2FA+ uses and how to make the plugin work for you, your players, and your staff.

## Authy
In order to use Authy, you must first [configure the plugin](https://github.com/egg82/2FAPlus/wiki/Configuration#Authy) to use it, then either reload the plugin or restart the server. Once that's done, you'll want to [download the Authy app](https://authy.com/download/) and set yourself up with an Authy account.

### New account

Finally, all you need to do is run `2faplus register authy` to register your phone number with the plugin's Authy system. (try `2faplus help` for more information on that command and its usage) - your device will get a notification about a new registration and you should see it appear in the Authy app's home screen.

The Authy app will generate new codes periodically. When you log in or use a command, just use whatever code happens to be on your device's screen at that time.

You will need to repeat these steps for everyone that wishes to use Authy.

## HOTP/TOTP with app

## HOTP with hardware key