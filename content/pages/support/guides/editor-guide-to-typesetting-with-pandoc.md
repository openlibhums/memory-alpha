# Editor guide to typesetting with Pandoc

The Pandoc plugin provides an option to generate HTML files from submissions in DOCX or RTF format and set these newly generated HTML files as galleys. To read about configuring Pandoc, see the [Pandoc plugin documentation](../plugins/pandoc.md).

To work on a file, find it under **Files for typesetting** and click **Options**. This will present two options:

!["The files for typesetting block."](../images/workflow/editor-typesetting-options.png)

- Convert  
   This option makes the file available for download to readers. This feature is useful when you want to make the original manuscript file available.

- Transform to HTML  
   This option transforms the manuscript file (DOCX or RTF) into an HTML file that displays the article within a web browser.

Once a file has been converted or transformed to HTML, it will be listed under **Current galleys**. If you have done both, it will display twice.

You can now edit the galley and manage images as outlined in the [Editor - typesetting guide](./editor-guide-to-typesetting.md#image-and-figure-files).

## Editing galleys

If needed, you can also edit galleys on Janeway. If it is installed on your journal, this is only available through a direct link by adding '/file-editor/' to the end of your journal homepage webaddress. If it is not available, contact your system administrator.

> [!TIP]
> If your journal is 'examplejournal.com', it is 'examplejournal.com/file-editor'. If your journal link looks like 'example.com/journal', it is 'example.com/journal/file-editor'.

On the file editor, you can find a table with all HTML and XML galleys in your journal - both published and unpublished. HTML galleys can be edited in either a rich-text editor or plain text editor. XML galleys can only be edited in a plain text editor (Pandoc will not generate XML files - so if you are using Pandoc exclusively, you will not see any XML files). To edit a galley file, you can click **Edit**.

> [!NOTE]
> A rich text editor will display content as it will appear on the page (like Microsoft Word or Google Docs). A plain text editor will display the code, rather than how the content will appear on the page.

You can now edit the galley and save it. Changes made through this editor cannot be undone once you have saved the galley. If you are making changes to an already published article, the changes will be visible to readers once you have saved the galley. Missing images must not be uploaded through this editor, but through the [**Image manager**](./editor-guide-to-typesetting.md#image-and-figure-files) within the typesetting interface.

**Part of:** [Typesetting](./editor-guide-to-typesetting.md).
**Next stage:** [Pre-publication](./editor-guide-to-prepub.md).
