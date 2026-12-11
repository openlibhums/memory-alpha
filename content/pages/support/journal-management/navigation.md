# Navigation

A journal's navigation bar (navbar) is customized through the **Content manager**.

The navbar is made up of two types of items:

- Fixed navigation elements that you can enable or disable.
- Custom navigation items that you create yourself.

Fixed navigation elements include:

- Home
- News
- Articles
- Issues
- Collections
- Editorial team
- Submissions
- Contact
- Start submission
- Become a reviewer

The default nav consists of a selection of enabled fixed navigation elements.

![The navigation panel, listing the default navigation items. Each item has an enable/disable button depending on the current state of the item. A modify nav-link for custom navigation items is at the top.](../images/default-nav.png)

To turn a fixed item on or off, click the **Enable** or **Disable** button next to it. The order of the fixed navigation elements cannot be edited directly. To see how to change the order of fixed navigation elements, see the section on **Modifying the navbar** following this section.

## Modifying the navbar

To add new, custom nav items or change the order of fixed nav items, click **Modify nav**.

This interface has multiple fields:

- Display name  
  The page title as it will display in the navigation bar.
- Link  
  For internal pages hosted on Janeway, compare the URL of your home page with the URL of the page you wish to link to. Copy anything that comes after the main home page URL here. For page options which are provided by Janeway, this will likely be "/page-name" or "journalcode/page-name" (e.g. "/articles" or "journalcode/articles"). For custom pages you have created, this will likely be "/site/page-name" or "journalcode/site/page-name".

  For external pages, this will be the full URL of the site or page you want to link to.
  If you want to create a header for a drop-down menu on your navigation bar that doesn't also appear as a link in that drop-down menu, leave this field blank.

- Is external  
  Select this box if you want to link to an external web page.
- Sequence  
  This controls the order in which custom items on your navigation bar appear in relation to one another.
- Has subnavigation  
  Select this box if you want to create a drop-down in your navigation bar from this item.
- Top-level nav item  
  If you want this link to fall under an existing drop-down in your navigation bar, select which one it should fall under.

<!-- ![Editing a custom nav item in the content management system](../../nstatic/content-edit-nav.png) -->

The built-in page options provided by Janeway cannot be reordered directly. To reorder these pages, click **Create a new nav item** to create a nav item with a custom position, following the same steps as you would for adding other pages to your nav bar. Make sure to disable the Janeway default version once the new item has been created.

  <!-- add the general navbar styling shenanigans -->

For footer navigation, see [footer navigation](../press-management/footer.md). This is only available at press level.

## Footer navigation

With some themes, you can put a navigation link in the footer rather than the top navigation bar.

Select the **For footer** checkbox, to switch the link to the footer. At the press level, only journals on [path mode](../press-management/journal-management-press-level.md#path-mode-and-domain-mode) support this feature.

<!-- ![Custom footer links in the path theme](../../nstatic/footer-path-custom-links.png) -->

Press managers can also create custom footer links that extend to all journal websites, such as for publisher policies.

To do so, create a navigation item and check the following checkboxes: **Is external**, **For footer**, and **Extend to journals**.

<!-- ![Custom footer links on a journal website set by a press manager.](../../nstatic/footer-olh.png) -->

## Styling

This page displays some general settings for controlling the styling of
your journal.

- Full width nav (only used by the Material theme)

<!--

No longer on this page:
- Display Editorial Team Images
- Enable Multi Page Editorial Team (splits the editorial team into pages
  by Group)
  -->
