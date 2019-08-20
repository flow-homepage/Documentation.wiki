This application will require a Chrome extension to access certain features. This is required as the extension must exist to make use of certain browser functionality, like retrieving recently closed tabs.

For the user without the extension installed, they'll simply be met with "Please Download" message inside of features that would require it. Clicking this link simply brings them to the Chrome store to download the free extension. After that, the features will become available on Flow Homepage.

Getting a little more technical, we use a few aspects of Chrome extensions:
1. background.js script
2. content.js script
3. messaging management within the browser
4. manifest.xml

Chrome extensions work by running an invisible background page complete with HTML and JS. This is the Chrome extension that can access the full suite of browser capabilities. We use ours to grab the recently closed sessions.

Chrome extensions can also inject content scripts onto pages that match the rules outlined in the manifest.xml. The manifest also outlines all needed permissions and all files that will be in use. The content scripts cannot access the full suite of browser functionality, but they can affect the page they are injected onto.

To complete our setup, our content script sends a message asking for the sessions. The background script has a listener waiting to hear such a message. Upon receipt, it gets the sessions and replies to the content script. Then, the content script can start to create the recently closed tabs widget.

