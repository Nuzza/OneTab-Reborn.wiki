### Context menu (browser toolbar)

<img alt="browser toolbar context menu" src="https://github.com/user-attachments/assets/eae5298c-3c8c-4ebd-beb2-9f5464d8a7b1" />

- Left-click the extension icon → pull (save and close) all tabs in the current window.
- Right-click the extension icon to open a menu:
  - Display OneTab → open the extension's main page.
  - Send all tabs to OneTab → same as left-clicking the extension icon.
  - Send only this tab to OneTab → send the active tab and insert it at the top of the newest tab group.
  - Send all tabs except this tab to OneTab → send every tab in the window except the active one.
  - Send tabs on the left to OneTab → send tabs left of the active tab.
  - Send tabs on the right to OneTab → send tabs right of the active tab.
  - Send all tabs from all windows to OneTab → pull every tab from every window (same as 'Pull all tabs').
  - Exclude this website from OneTab → prevent the current site from being saved and closed by OneTab (does not block sending a single tab via the right-click menu option 'Send only this tab').
  - Named tab groups (submenu) → lists all named groups and offers the same send/display options targeted at the chosen named group (visible only when named groups exist).

---

### Context menu (web pages)

<img alt="web page link context menu" src="https://github.com/user-attachments/assets/ac7c603b-8f7f-4903-9ec1-1738b67d9dc0" />

- Right-click a non-link → shows the same options as right-clicking the extension icon.
- Right-click a link → shows the same extension options plus the following:
  - Send this web link to OneTab → save the link as a new tab group.

---

### Main page (All saved tabs)
Header buttons:

<img alt="main page header buttons" src="https://github.com/user-attachments/assets/ec9dd8d3-3f3f-4677-9834-c641632cdf5b" />

- Pull all tabs → pull all tabs from all windows.
- Share → create a shared page on the OneTab servers containing all saved tabs.
- Settings → open the settings page in a new tab.
- Export / Import → open the import/export page in a new tab.
- About / Feedback → open the OneTab Reborn GitHub repository.

Tab group actions:

<img alt="main page tab group buttons" src="https://github.com/user-attachments/assets/8d791c24-9754-4056-9dde-d100db48153f" />

- Open icon → open all tabs from the group in the current window and delete the group (deleting is prevented while locked).
- Delete icon → shows confirmation and deletes the group (deleting is disabled, and an alternative message is displayed while locked).
- Share icon → share just that group (same method as page share).
- Rename icon → show a text box to set the group name (also triggered by left-clicking the tab-count or group name).
- Lock icon → opening actions will not remove them from the group, deleting actions are disabled, and tabs cannot be rearranged while locked.
- Star icon → pin the group to the top; multiple starred groups appear in the order starred.
- Help icon → open the GitHub help page in a new tab.

Tab-level actions:

<img alt="main page tab" src="https://github.com/user-attachments/assets/59f9915d-c270-43c9-a8fb-293c62b72fcb" />

- Left-click a tab → open the tab and remove it from the group (deleting is prevented while locked).
- Left-click and drag a tab → reorder within the group or move to another group; dropping on a tab inserts it above (dragging is disabled while locked).
- Hover over a tab → shows a delete icon to remove that tab from the group (delete icon is hidden while locked).

---

### Settings page

<img alt="settings page" src="https://github.com/user-attachments/assets/4aeb6aea-32e0-46d0-86f8-2d8f72bf2051" />

Restore destination (when a group is restored):
- Always the current window (default).
- Always a new window.
- New window, unless OneTab is the only tab in the current window.

Pinned tabs:
- Don't send pinned tabs to OneTab (default).
  - You can still manually send a pinned tab using the page right-click menu → Send only this tab to OneTab.
- Allow pinned tabs to be sent to OneTab.
  - OneTab remembers the pinned state when restoring.

Startup:
- Do not open OneTab automatically (default) (open manually via right-click → Display OneTab).
- Display OneTab on the first browser start.

Restore behaviour:
- Open and remove from OneTab (default) → restored tabs are removed from your OneTab list. Use Ctrl/Cmd/Shift while restoring to keep them. Locked groups won't remove tabs until unlocked.
- Keep in OneTab → restored tabs remain in OneTab. Manually delete entries with the X icon or the Delete All button.

Duplicates:
- Allow duplicates (default).
- Silently reject duplicates → if a URL already exists in OneTab, it won't be added when sending multiple tabs; sending a single specific tab via the right-click menu will still allow duplicates.

---

### Import / Export page

<img alt="import and export page" src="https://github.com/user-attachments/assets/70fdfaa5-ff8c-49f3-b41f-83e06ed3d282" />

- Import → paste URLs into the textbox and left-click Import → a new tab group is created for each line (URLs separated by spaces/new lines).
- Export → textbox shows a list of all URLs currently saved in OneTab.

---

### Extension shortcuts (browser shortcuts page)

<img alt="extension shortcut page" src="https://github.com/user-attachments/assets/9ea46d08-2df4-4500-a1cd-ef785668da7a" />

- Activate the extension → same as left-clicking the extension icon.
- Display OneTab → open the main page.
- Send the current tab to OneTab → same as 'Send only this tab to OneTab.'

---

### Data safety
- Saved tabs will persist across browser closes and computer restarts.
- **Important: Updating the extension resets OneTab Reborn and will remove all saved tabs. Export or back up your tabs before updating to avoid data loss.**