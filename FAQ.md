## Does ColdFox support extensions?

ColdFox is based on [Electron](https://github.com/electron/electron/), which does not include the necessary support for extensions. While we're interested in supporting extensions in the future, doing so is a very large project that requires a lot of time and ongoing effort to maintain. If this is something you're interested in working on, let us know!

ColdFox does support [userscripts](https://github.com/minbrowser/min/wiki/userscripts), which can do some of the same things extensions can - see the linked page for a list of available scripts and instructions on how to write your own.

## I can't sign in to my Google account.

Sometimes, when you attempt to sign in to your Google account, you may see an error message that says, "Couldn't sign you in. This browser or app may not be secure."

Google sometimes blocks browsers that it does not recognize, which includes ColdFox. It is sometimes possible to sign in by changing your user agent to one that matches a supported browser. To do this, look [here](https://github.com/minbrowser/min/issues/868) for a supported user agent. Open the ColdFox settings, check "Use a custom user agent", and paste in the user agent you would like to use. Reload the Google sign in page, and sign in. Once you have successfully signed in, disable "use a custom user agent".

## When I start ColdFox, I only see a blank white screen.

Sometimes, this happens when ColdFox doesn't support your graphics card. To fix this, find the ColdFox shortcut on your desktop, edit it by adding a `--disable-gpu` argument after the path to the ColdFox executable, then relaunch ColdFox from this shortcut.

If this doesn't work, please [open an issue](https://github.com/minbrowser/min/issues/new/choose).
