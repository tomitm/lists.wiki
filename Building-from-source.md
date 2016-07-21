### Getting started
_Prerequisites: You're going to need Chrome, git, node, and npm installed._ 🎈 

1. Clone this repo 📂
  - `git clone https://github.com/tomitm/lists.git && cd lists`
  - _Note: if you're planning on contributing, don't forget to fork first!_
2. Install dependencies 💃
  - `npm install`
3. Setup configuration 🔧 
  - Create a file named `config.json` with the content from below
4. Build 🔨
  - dev: `npm run build`
  - dist: `npm run build-dist`
5. Load extension to Chrome 🎉
  1. Navigate to `chrome://extensions`
  2. Enable developer mode
  3. Click _Load unpacked extension_
  4. Select the `app` directory from the git directory

### Watching
Rollup is a great light-weight bundling tool which I've found really handy for this project. It's still in early stages, and it only recently gained watch support.

1. Install Rollup's watch module globally
  - `npm install -g rollup-watch`
2. Run build with watch parameter
  - `npm run build -- --watch`

You'll also need to open `chrome://extensions` and reload the extension in there every time you make a change.

### Configuration (`config.json`)
Currently the only use for this is error reporting, used in production builds. `raven` is the server configuration and `ids` is a url whitelist of what to report. The below is the minimal setup to get a local working working.

_Note: Ideally this shouldn't be required for a dev build to succeed, so I've opened [#6](https://github.com/tomitm/lists/issues/6) to resolve that._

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