### How to close the popup using keyboard?
> - <kbd>Alt</kbd> + <kbd>F4</kbd>
> - <kbd>Ctrl</kbd> + <kbd>W</kbd>
> - <kbd>Escape</kbd> key (if enabled in the extension settings)

### What keyboard hotkeys are available? 
> This extension implements the following keyboard hotkeys: 
> 
> | Action Description                                      | Default Hotkey         |
> |---------------------------------------------------------|-------------------------|
> | Open popup window in the main window                    | <kbd>Alt</kbd> + <kbd>Y</kbd>      |
> | Open the currently opened page in a popup window        | <kbd>Alt</kbd> + <kbd>P</kbd>      |
> | Search selected text in a popup window <br>*(or open empty search page if no selected text found)*| <kbd>Alt</kbd> + <kbd>S</kbd>      |
> | Translate selected text in a popup window <br>*(or open empty translate page if no selected text found)*| <kbd>Alt</kbd> + <kbd>T</kbd>      |
> 
> You can change these hotkeys these ways: 
> - In Chromium-based browsers (Chrome, Edge, Vivaldi, Brave etc), navigate to `chrome://extensions/shortcuts` and scroll down to *Open in Popup Window* category
> - In Firefox, navigate to `about:addons`, click cogwheel icon in top right corner and select "Manage Extension Shortcuts" ([more details](https://support.mozilla.org/en-US/kb/manage-extension-shortcuts-firefox))

### Will this extension slow down my browser?
> Open in Popup Window is created to be as lightweight, performant and minimalistic as possible. With built content script being less around 10 KBs, and the overall packed extension being around 50 KBs, it sticks to these goals quite well. It is so tiny that you won't even notice it's there, up until you need it.    

### How to open page from the popup in the main window? 
> You can do it in 2 ways: 
> - By maximising the popup window, either by clicking the "Maximize" titlebar button or by dragging it to the top edge of the screen ([doesn't work](https://bugzilla.mozilla.org/show_bug.cgi?id=1762975) in Firefox)
> - Using "Open popup window in the main window" keyboard shortcut (default: <kbd>Alt</kbd> + <kbd>Y</kbd>)
> - By right clicking on the page in popup window and selecting "Open page in main window"
> 
> <details>
>     <summary>Demonstration</summary>
>     <img src="https://github.com/emvaized/open-in-popup-window-extension/blob/main/screenshots/open-in-main-window.png?raw=true" />
> </details>

### On Mac OS, popup windows do not appear in the fullscreen mode
> Due to the specifics of fullscreen mode on Mac OS (fullscreen apps separate in their own Desktop space), popup windows do not appear above the fullcreen window. They either open on the "main" desktop (Firefox), or as a new fullscreen window (Chrome). To use this extension on Mac OS, you would have to open browser not in the fullscreen mode.

### How to make popups remain always on top? 
> Unfortunately, browser extensions currently are [not capable](https://github.com/w3c/webextensions/issues/443) of manually setting the "always on top" flag. 
>
> But you can use third-party programs in your system which can do it, for example [PowerToys](https://github.com/microsoft/PowerToys) on Windows. Don't forget to disable autoclosing popup window when it loses focus in the extension settings.

### How to use the new feature "Reopen new single tab windows as popup windows"?

> This powerful feature, introduced in version `0.3`, allows to extend extension abilities and open any link anywhere as a popup window. With this option enabled, extension will be waiting in the background for any new windows to open, and once a new window with only one tab opens, it will reopen it as a popup. 
>
> This way it can operate with links, which it couldn't access otherwise, for example: sites on new tab page, in bookmarks panel, links on browser-protected pages (`chrome://`, `about:`) etc. You could create a popup window the following ways:
>
> - Using right click context menu and selecting "Open in new window"
> - <kbd>Shift</kbd> + left click in Firefox (+ <kbd>Ctrl</kbd> in Chrome) – this will essentially duplicate extension's "Open with mod+click" option
> - <kbd>Shift</kbd> + <kbd>Enter</kbd> in Firefox (+ <kbd>Ctrl</kbd> in Chrome) on any focused element, for example search suggestion in address bar
> 
> Popup windows opened this way could not be positioned by mouse cursor location, so an alternative "Fallback popup window location" setting will be used ("Center" by default)

### How to use "Reopen tabs opened by page as popup windows"?

> With this option enabled, new tabs opened by another tab (usually those opened by clicking links with `target: _blank`) will be automatically reopened as popup windows. This setting has an additional option to do it only for pinned tabs, which is _enabled_ by default.

### Private windows are not reopened as popups with this option enabled

> You might need to manually allow this extension to run in private windows

### How to reopen externally opened links as popup windows — similar to _Little Arc_ feature from the Arc browser? 

> It is possible in Firefox by toggling the `Reopen new single tab windows as popup windows` feature and setting `browser.link.open_newwindow.override.external` config to `2` on `about:config` page

### What features are browser-specific?
> Features of this extension may vary depending on which browser are you using due to technical availability. On Firefox, you may get slightly more limited experience. 
>
> #### <img src="https://www.gstatic.com/marketing-cms/assets/images/aa/d2/356851cc4224bc17a230a98e6000/chrome.webp=s48-fcrop64=1,00000000ffffffff-rw" height="16" width="16"/> Chrome-specific features (also Edge, Opera, Vivaldi, Brave etc)
> - [x] Option to remember popup window size on manual resize (_improssible in Firefox_ – [bug report](https://bugzilla.mozilla.org/show_bug.cgi?id=1762975))
> - [x] Option to open page in the main window on clicking "Maximize" window button (_improssible in Firefox_ – [bug report](https://bugzilla.mozilla.org/show_bug.cgi?id=1762975))
> - [x] Excluding "always on top" windows from "Close popup when normal window is focused" (may not work in Firefox)
> 
> #### <img src="http://blog.mozilla.org/design/files/2019/10/Fx-Browser-icon-fullColor.svg" height="16" width="16"/> Firefox-specific features
> - [x] `Escape` key press during drag-and-drop cancels the "open in popup window" action ([not available](https://github.com/emvaized/open-in-popup-window-extension/issues/24#issuecomment-2993699343) in Chrome) 
> - [x] Middle click on "Open page in main window" context menu opens it in the background unfocused

### What additional triggers are available on page? 
|                     | Links | Images | Selected text |
|---------------------|-------|--------|---------------|
| Shift+Click         | ✓     | ✓      | ✗             |
| Long Click          | ✓     | ✓      | ✗             |
| Double Shift        | ✓     | ✓      | ✓             |
| Drag & Drop         | ✓     | ✓      | ✓             |

### Popups open on a wrong monitor in Firefox?
It is possible that your browser hides real screen dimensions of your monitors from websites if [Enhanced Tracker Protection](https://support.mozilla.org/en-US/kb/firefox-protection-against-fingerprinting) is enabled. It might prevent the extension from correctly detecting your screen and calculating the position of the popup window.