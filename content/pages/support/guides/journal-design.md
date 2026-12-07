# Journal design

This guide takes you through designing a journal website on Janeway. It covers the theme, images, homepage, navigation and styling. You don't have to follow these steps in order, and everything can be edited again at a later point.

## Before you start

### Who can do what

- Editors and journal managers can select a theme, upload images, and configure the homepage and navigation.
- Users with staff permission can add custom CSS with the [Custom styling](../plugins/custom-styling.md) plugin, if installed.
- A system administrator installs plugins and custom themes.

### Where to find the settings

Most design settings are under **Journal settings** through the Manager dashboard:

- **General**: the journal theme.
- **Homepage**: the features on your journal's homepage.
- **Images**: the journal logo and default images.
- **Content manager**: lets you configure journal navigation.
- **Styling**: display options for the navigation bar.

### What you need

- Your journal logo, ideally as an SVG file. A PNG file is the next best format.
- Default images for issue covers, article banners and article thumbnails, if you wish to use these.
- A favicon; the small icon shown in browser tabs.
- Your brand colours and fonts, if you plan to use custom styling.

For sizes and formats, see [Image guidelines](../journal-management/image-guidelines.md).

## Choosing a theme

The theme determines the layout and appearance of a journal's website. All themes give readers the same content and features, but they differ in layout, how they display images, and in how well they suit custom styling.

Janeway comes with three themes: OLH, Material and Clean. <!-- From Janeway 1.9, a fourth theme, Clarity, is available.

| Theme                           | Choose it if                                                                                                                               |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --- |
| Clarity (Janeway 1.9 and later) | You want the most accessible theme, with a choice of colour palettes.                                                                      |
| Clean                           | You want a minimal design with fewer images. It is the most accessible theme pre-Janeway 1.9.                                              |
| OLH                             | You want Janeway's default theme. It offers a wide range of CSS colour variables for custom styling.                                       |
| Material                        | You want a layout based on Google's Material Design. Material is the hardest theme to customize, and doesn't support some display options. | --> |

To change the theme, on the **Manager** dashboard, click **General**, choose a theme under **Journal theme**, and save by clicking **Submit**.

For a comparison of the themes and the settings that apply to each, see [Themes on Janeway](../journal-management/themes.md).

> [!TIP]
> If your changes don't appear on your journal's website, [clear the cache](../journal-management/clearing-the-cache.md).

## Adding your images

Upload your journal's images on the **Images** page. Most of them are defaults: if an article or issue has no image of its own, Janeway uses the journal's default instead.

- Header image  
  Your journal logo, shown in the site header.
- Large image  
  The default banner for article pages and homepage carousel items.
- Press override image  
  Replaces the press logo in the footer.
- Cover image  
  The default issue cover, also used for the journal's listing on the press website.
- Thumbnail image  
  The default square image shown next to articles in lists.
- Favicon  
  The icon shown in browser tabs.
- Profile image  
  The default image on profile and editorial team pages.

For recommended sizes and more information on where each image appears, see [Image guidelines](../journal-management/image-guidelines.md).

## Seting up the homepage

On the **Home page** settings page, you can choose what features appear on the journal homepage and in what order. Features include a carousel, the current issue, featured articles, popular articles and news.

For each feature and its options, see [Homepage customisation](../journal-management/homepage-customisation.md). For the carousel, see [Carousel configuration](../journal-management/carousel.md).

## Seting up navigation and the footer

The navigation bar links to the main pages of your journal's website. You can turn the built-in links on or off, and add your own. See [Navigation](../journal-management/navigation.md).

The footer is set at press level, so it is the same for every journal on the press. A press manager can add a postal address, contact details and footer links. See [Journal footer](../press-management/footer.md).

## Adjust the styling options

The **Styling** page has two display options for the navigation bar:

- **Enable journal title in navbar**: shows the journal's title in the top bar of the site. The Material theme doesn't support this.
- **Full width navbar**: makes the navigation bar span the full width of the page. Only the Material theme uses this.

## Add custom styling

To change colours and fonts, a user with staff permission can add custom CSS through the [Custom styling](../plugins/custom-styling.md) plugin. Each theme uses a different framework, so the CSS you need depends on the theme. The plugin page lists the variables each theme provides.

<!-- If you use Clarity, you can choose a colour palette before writing any CSS. See [Clarity](../journal-management/themes.md#clarity). -->

## Check accessibility

When styling a journal, especially when implementing custom CSS, it is adviseable to ensure the design choices are accessible to the widest possible range of people. The following are a (few, non-exhaustive) steps you can take the ensure this:

- Check the colour contrast in your logo and cover images. Aim for a contrast ratio of at least 4.5:1 between text and its background.
- Avoid small text or fine detail in your logo, as it is shown at a height of 90px.
<!-- - Add alt text to your journal images (Janeway 1.9 and later). -->
- If you use custom styling, check the contrast of any colours you use.

<!--From Janeway 1.9, readers can also switch your journal to a high-contrast view with the **Accessibility mode** toggle in the site header. The toggle is on by default. To turn it off, open **All settings** and search for **Accessibility mode**. -->

For the accessibility page linked from the footer, see [Displaying custom accessibility information](../accessibility/displaying-accessibility-information.md).

## Related pages

- [Themes on Janeway](../journal-management/themes.md)
- [Image guidelines](../journal-management/image-guidelines.md)
- [Custom styling](../plugins/custom-styling.md)
- [Setting up your journal](./journal-setup.md)
