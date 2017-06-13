## Installation

You could download the extension files from http://seagatesoft.com/download/webdext-chrome.tar.gz or build them on your own (see instruction below).

### Build the extension files
1. Install [NodeJS](https://nodejs.org) and [NPM](https://www.npmjs.com/)
2. Clone Webdext repository `git clone git@github.com:seagatesoft/webdext.git`
3. Enter Webdext directory and run `npm install`
4. Run `gulp build-chrome` and the extension files will be built into `build` directory

### Install the extension
![Install Chrome extension](https://dl.dropboxusercontent.com/s/rbqyph2lfgrdm3g/load_unpacked_extension.png)
1. Open `chrome://extensions/` on your Chrome/Chromium
2. Check "Developer mode" checkbox
3. Click "Load unpacked extension" button
4. Browse to the directory where extension files saved and click "Open"