### Getting started
> _Prerequisites: You're going to need Chrome, git, node, and npm installed._ 🎈 

1. Clone this repo 📂
  - `git clone https://github.com/tomitm/lists.git && cd lists`
  - _Note: if you're planning on contributing, don't forget to fork first!_
2. Install dependencies 💃
  - `npm install`
3. Build 🔨
  - dev: `npm start`
  - prod: `npm run prod`
4. Load extension to Chrome 🎉
  1. Navigate to `chrome://extensions`
  2. Enable developer mode
  3. Click _Load unpacked extension_
  4. Select the `app` directory from the git directory

### Watching
Running `npm start` will watch for changes and automatically compile when it detects one.

You'll also need to open `chrome://extensions` and reload the extension in there every time you make a change, since Chrome isn't aware of changes.

### Configuration
> _Note: This isn't required for development, only production builds._

There's a couple of environment variables necessary for configuring error reporting during runtime, and also uploading the output to Sentry and Chrome Webstore at build time when a release is tagged.

The following are required for `npm run prod`
- `NODE_ENV`
- `RAVEN_DSN`
- `EXTENSION_ID`

The following are required for `npm run release`
- `SENTRY_BASE`
- `SENTRY_ORG`
- `SENTRY_PROJECT`
- `SENTRY_API_KEY`

> #### Prior to `v3.1.0`
Currently the only use for this is error reporting, used in production builds. `RAVEN_DSN` is the error reporting server URL and `CHROME_WEBSTORE_ID` is used in a regex to whitelist reported errors. These values are directly replaced in source, so strings will need to be double quoted.
```json
{
  "RAVEN_DSN": "'...'",
  "CHROME_WEBSTORE_ID": "'...'"
}
```

> #### Prior to `v3.0.0`

> Builds will fail unless `config.json` exists (not an issue post-3.0.0), so you'll need to create it with the following content:
```json
{
  "raven": {"DSN": ""},
  "ids": []
}
```

***

### I'm not a developer and none of this makes sense to me
👋 No worries! There's no need for you to do any of this to use this extension.

Just pop over to the [Chrome Web Store](https://chrome.google.com/webstore/detail/twitter-lists-redux/kcincllgjifchjihkklkcfdniofcjahb), hit _Add to Chrome_, and you're set!