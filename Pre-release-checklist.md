To make sure everything works as expected these steps are to be followed before releasing a new version:

### Important questions to ask before review

- Is there any important change that might be worth being cautious about?
- What effects might this update have on existing users of the extension?

### Update

Prior to trying the new version make sure you have the old one installed (you can usually get it from the Chrome Web Store).

After updating the new extension should preserve the options set before.

### Installation

Install the extension from
https://github.com/duckduckgo/chrome-zeroclickinfo


### After installation

- There should be a popup button in the top right corner with DDG icon

- Context menu answers should be available 
  - test by highlighting any meaningful term and use right click. The
    'Ask Dax' item in context menu should change to answer from the ZCI
    API

- Hotkey should be installed
  - test by pressing Command+Option+G on Mac, Alt+G everywhere else

- On Windows, DuckDuckGo should be the selected search engine.

- Pressing `d` and then `<Space>`, then typing the query and pressing `<Enter>` should lead to the DDG SERP for that query.


Popup:

- searching from the popup (opened by hotkey or clicking on the icon)
  should lead you to DuckDuckGo SERP page with the term you searched for

- clicking on checkboxes should do what you'd expect them to do
  - there is a known bug when you enable and disable the 'DDG as
    default' option -- it will very probably warn you that DDG is
    already present in the system.

- clicking on bang buttons should add bangs to the query


### On uninstall

- the extension should clean up the search engine

### Post review

- make sure to check the response that happens after this update goes live
