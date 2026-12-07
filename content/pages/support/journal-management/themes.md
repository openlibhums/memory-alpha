# Design themes on Janeway

A theme determines the layout and appearance of a journal's public website. All themes give readers the same content and features. They differ in layout, how they display images, and in how well they suit custom styling.

Janeway has three themes: OLH, Material and Clean. <!-- From Janeway 1.9, a fourth theme, Clarity, is available. -->

## Comparign the themes

| Theme    | Based on                                       | Main differences                                                                                                         |
| -------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Clean    | Bootstrap                                      | Minimal, with a narrower page layout and fewer images. Doesn't show images on the issue page. The most accessible theme. |
| OLH      | Foundation                                     | Janeway's default theme. Offers a wide range of CSS colour variables for custom styling.                                 |
| Material | Materialize, based on Google's Material Design | The logo and navigation links share one line in the header. The hardest theme to customize with custom styling.          |

<!--| Clarity | Bootstrap  | The most accessible theme from Janeway 1.9. Has four built-in colour palettes. | -->

For the framework versions and the CSS variables each theme provides, see [Theme resources](../plugins/custom-styling.md#theme-resources) on the Custom styling page.

<!-- example images I guess -->

### Settings that vary per theme

Some display settings only work with specific themes:

| Setting                            | Where to find it    | Themes                       |
| ---------------------------------- | ------------------- | ---------------------------- | ------------- | --- |
| **Enable journal title in navbar** | **Styling**         | Clean and OLH. Not Material. |
| **Full width navbar**              | **Styling**         | Material only.               |
| **Press override image**           | **Images**          | Not Material.                |
| <!--                               | **Clarity palette** | **General**                  | Clarity only. | --> |

On Material, a wide logo and navigation links can overlap on narrow screens. If your journal has five or more navigation links, group similar links in a drop-down menu.

## Change your journal's theme

Editors and journal managers can change the theme.

1. On the **Manager** dashboard, in the **Journal settings** panel, click **General**.
2. Under **Journal theme**, choose a theme. The list shows all themes installed.
3. Click **Submit** to save your changes.

The new theme applies to your journal's whole public website straight away. It doesn't change your content, images or settings.

> [!TIP]
> If the new theme doesn't appear on your journal's website, [clear the cache](./clearing-the-cache.md).

 <!--
## Clarity
 
Clarity is available from Janeway 1.9. It is a newer theme, designed to be more accessible than the other themes. If you are on Janeway 1.9 or higher and **Clarity** isn't in the **Journal theme** list, contact your system administrator.
 
### Colour palettes
 
Clarity has four colour palettes:
 
| Palette | Description |
| --- | --- |
| `evergreen` | Dark green header. This is the default. |
| `ocean` | Dark blue header. |
| `cardinal` | Dark red header. |
| `paper` | White header with neutral accents. Suits journals with a prominent logo. |
 
When you choose Clarity as the journal theme, the **Clarity palette** setting appears on the **General** page. Choose a palette, and then click **Submit**. You can also find the setting in **All settings**.
 
For finer control over colours, use the [Custom styling](../plugins/custom-styling.md#clarity) plugin. -->

## Related pages

- [Journal design](../guides/journal-design.md)
- [Image guidelines](./image-guidelines.md)
- [Custom styling](../plugins/custom-styling.md)
