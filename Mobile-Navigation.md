## 1. Navigation
The main navigation menu for mobile is easily identifiable on the top of the screen. For this first drafting phase, we considered reducing the number of icons to contain only the most useful for the user, given the limited horizontal space and issues that may arise with notched devices - as opposed to the desktop version, where the navigation can expand in full. 

The result is a clean layout that obeys the three principals of [drawer navigation](https://material.io/components/navigation-drawer/#usage): identification, organization and context. As such, through a process of context and familiarity, the user can easily understand how the menu works, from left to right, by:

- Clicking the hamburger icon to expand the drawer;
- Using the search function (when visible on the top nav, after scrolling);
- Interacting with the avatar, which alerts for new notifications on mobile.

### 1.1. Search
As the search is a prominent feature in past and newer versions of the OAE, we looked to the mobile version of other websites which are highly search based - such as Wikipedia and Google - to better understand how to integrate it in an intuitive way. 

At first, the search bar is under the nav, where it's displayed in full. When scrolling down, the bar is hidden and the icon appears next to the avatar on the nav, where it expands after being clicked.

![nav-github-01](https://user-images.githubusercontent.com/9168624/78689730-91aff980-78ee-11ea-8884-45266c643e2e.png)

[1] Sequence demonstrating the behaviour of the search bar works after scrolling (the field is hidden on the app and appears on the top nav, where it can be expanded).

### 1.2. Avatar
The avatar has a simplified function on the mobile version of the OAE. While it contains a list of items on desktop (logout, enable dark/light mode, settings), these were instead integrated in the drawer menu, instead allowing for a more focused use by alerting the user of new notifications.

### 1.3. Drawer Menu
Clicking the hamburger icon opens a drawer menu that slides from the left side of the screen, as the menu is only visible after interacting with the triggering icon. We concluded his would be the most suitable approach for small devices, as it keeps the various features and functions available in the desktop version organized in an intuitive way that allows the user to quickly navigate between unrelated destinations.  

### 1.4. Context Change
Included at the top of the menu, the context change dropdown has the same function as the one present in the desktop version. The context dropdown should be used when the goal is to switch between groups or access the user area. 

### 1.5. Shortcuts
The drawer menu has two levels of navigation hierarchy. While the first would be used to switch between pages, the second is a list of the latest groups that have been updated with new content. The end of the highlighted section displays the number of notifications missed. 

As such, the user can be notified of any updates both by either opening the drawer menu or browsing the app normally.

![mobile-v3-all-01](https://user-images.githubusercontent.com/9168624/81245947-3b79c780-900e-11ea-8714-2a8e5a8526bc.png)

[2] Dashboard prototype with a drawer menu that slides in from the left as an overlay. To open the menu, the user must click the menu icon button (hamburger).