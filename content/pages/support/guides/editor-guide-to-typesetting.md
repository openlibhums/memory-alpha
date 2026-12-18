# Editor guide to typesetting

This stage covers typesetting and proofreading of typeset files. This guide will provide the following information:

- [An outline of the typesetter page.](#the-typesetting-stage)
- [Information on files relevant to typesetting.](#typesetting-files)
- An overview of the three types of typesetting workflows.
  - [Uploading galleys yourself.](#upload-galleys-yourself-workflow)
  - [Converting files within Janeway.](#generating-typeset-files-with-janeway-workflow)
  - [Working with an external typesetter.](#working-with-a-typesetter)
- [An overview of the proofing workflow.](#proofing)
- [Information on managing typeset files.](#managing-typesetting-files)
- [Managing image and figure files](#image-and-figure-files).
- [Advanced styling with CSS and XSL files.](#advanced-styling)
- [Finishing the typesetting stage.](#finishing-up)

## The typesetting stage

The typesetting overview screen shows all articles in typesetting, with their status.
You can **Claim** an article to indicate who is managing its typesetting (this doesn't restrict other editors' access). To see all your claimed articles, use the filter in the top-right corner to show only **My assignments**.

After selecting an article, you will be taken to the typesetting page. This page is divided into blocks:

- At the top, you can see the rounds which are used for both typesetting and proofing, similar to the peer review page. From here, you start rounds and assign typesetters and proofreaders.

  ![The typesetting page.](../images/workflow/editor-typesetting-rounds.png)

- Under this, there is **Files for typesetting**, where files used in typesetting are listed - this includes manuscript files, images and any pre-existing galleys.

- This is followed by **Galleys**, which lists typeset files (galleys) which will become available to readers.

  !["The files for typesetting and current galleys blocks."](../images/workflow/editor-typesetting-files-blocks.png)

- Finally, **Optional files** contains the supplementary files (data files, appendices, etc.) and (if used) source files (intermediate files used by typesetters, e.g. Adobe InDesign files).

- The **Actions** block, where you can start new rounds or complete typesetting, is on the right-hand side - similar to the peer review and copyediting stages.

  ![The typesetting page with the Actions block highlighted.](../images/workflow/editor-typesetting-actions.png)

You can see the typesetter's view and their experience of the workflow in the [typesetter guide](./typesetter-guide.md).

## Typesetting files

Galleys are typeset files used for proofing and displaying content. Typeset files typically include, but are not limited to:

- PDF files
- HTML files
- JATS-XML files

All typeset files will become available for download from the article page once the article is published. Janeway can display JATS XML or HTML galleys and list other formats as downloads.

## File labels

When uploading typeset files, Janeway will ask you to set a label. The label will be displayed publicly in the option to download a file as 'Download [label]'. So if you set the label as 'PDF', it will be 'Download PDF'.

Labels can also be used to denote the language of a file to readers. For instance, labelling a PDF file as 'PDF (EN)' and another as 'PDF (ES)' will allow readers to download the correct PDF for their language.

For PDF, XML and HTML files, Janeway can automatically set the label to the file type if left blank. For other file types, it will default to 'OTHER' if left blank.

## Supplementary files

Authors can upload supplementary files to Janeway as part of their submission, such as data files or appendices. If the intention is to host the file on Janeway (as opposed to an external repository, e.g. FigShare or Zenodo), editors can create a supplementary file and assign it a DOI within Janeway. This option is found at the bottom of the page, under **Optional files**. If the file isn't already uploaded to Janeway, you can opt to upload a new file.

You should set the supplementary file in advance of sending the article for typesetting, where possible, and notify the typesetter (if you use external typesetters). They will be able to see the file record and the DOI that has been assigned to it.

## Upload galleys yourself (workflow)

The **Public** checkbox controls whether readers can see the file after the article is published. It is ticked by default. Editors decide which files are public. This depends on the journal, but public files are usually the final galleys and supplementary files. If you work with a typesetter, tell them in your instructions which files to leave unticked.

![The Current galleys-block, with no typeset files uploaded yet, and the Upload new typeset file-button highlighted.](../images/workflow/editor-typesetting-upload-new-typeset-file.png)

When uploading an HTML or XML file with images, they must be uploaded separately, as HTML and XML files do not contain the images themselves (like a DOCX or PDF file might). Images can be uploaded by clicking the <!-- ../../support/images/edit-icon.png --> **Edit** icon and using the upload functions on the page it leads to, for more information see: [Images and figure files](#image-and-figure-files). You can also <!-- ../../support/images/download-icon.png --> **Download** the file or <!-- ../../support/images/preview-icon.png --> **Preview** it, using the respective icons.

![Current galleys blocks, with the various buttons highlighted.](../images/workflow/editor-typesetting-galley-buttons.png)

> [!CAUTION]
> Do not use the image or galley upload for supplementary files. See [Supplementary files](#supplementary-files) for more information.

## Generating typeset files with Janeway (workflow)

Janeway also offers the option to convert manuscript files using the [Pandoc plugin](https://github.com/BirkbeckCTP/pandoc), which can generate HTML galleys from a Microsoft Word document. For a full guide on how to manage typesetting with Pandoc, see [Typesetting with Pandoc](./editor-guide-to-typesetting-with-pandoc.md).

If you are interested in using the Pandoc plugin, contact your System administrator.

## Working with a typesetter

This section outlines how to work with an external typesetter, including assigning tasks, reviewing their work, and assigning revisions (if needed). You will need to set up an account for your typesetter. If you have not done this yet, see [Account management](../accounts-and-roles/managing-user-accounts.md) for more information.

### Assigning a typesetter

Click **Assign a typesetter** to open the typesetter assignment page and start a new typesetting assignment.

![The typesetting page for an article, with the Assign a typesetter-button highlighted. An Assign a proofreader button is below it.](../images/workflow/editor-typesetting-assign-typesetter.png)

You can now do the following:

1. Select a typesetter.
2. Select the files you would like this typesetter to work on. If any galleys are already uploaded, you can select galleys for correction as well.
3. Set a due date.
4. Add any notes, e.g. what file types you would like.
5. Send a notification email to the typesetter (or skip this step).

> [!TIP]
> You can customize the typesetting instructions through the [typesetting guidelines setting](#typesetting-guidelines-setting), in order to avoid having to repeat instructions in the notes box on every typesetting assignment.

If no issue has been set yet for this article, you can do this now. Typesetters may need this information (especially if working with JATS-XML).

There is no limit on the number of typesetters you can assign at one time.

> [!TIP]
> Typesetters automatically access all images/figure files uploaded by the author and the article metadata. Verify metadata is production-ready via **Actions > View metadata** before assignment.

### Typesetting guidelines

Typesetters see your journal's typesetting guidelines on their assignment page. To change them, edit the **Typesetting guidelines** setting: on the Manager dashboard, click **All settings** and search for `typesetting_guide`.

![The All settings page filtered by "typesetting_guide", showing the Typesetting guidelines setting.](../images/typesetting-guidelines.png)

### Reviewing the typesetting task

Once the typesetter has completed their task, you will receive an email notification.

![The typesetting page with a complete typesetting assignment. The review typesetting button is highlighted.](../images/workflow/editor-typesetting-review-typesetting.png)

You can now review the typesetting task and select one of the following three options:

- **Request corrections**  
  If you notice a problem with the typeset files straight away, you can request corrections from the typesetter. See [Requesting corrections](#requesting-corrections).
- **Proofing required**  
  Accept the typeset files and record the decision to send the files for proofing.
- **Accept**  
   If no (further) proofing or corrections are required, you can accept the files. To finish the stage, see [Finishing up](#finishing-up).

![The manage assignment block, where an author can make decisions about the typesetting assignment.](../images/workflow/editor-typesetting-review-typesetting-decision.png)

## Proofing

This part of typesetting is used to check galley files for any issues before they are published. This involves sending the files provided by the typesetter to the authors, and potentially other editors, for proofreading. Janeway allows you to create a proofing task, where authors and/or editors can be invited to proof the typeset files.

### Requesting proofreading

Once a typeset file has been uploaded by either a typesetter or editor, proofreading will become available.

Click **Assign proofreaders** to open a new proofing task.

![The typesetting page for an article with a completed typesetting task. Below the note "This article requires proofing.", the Assign proofreaders-button is highlighted.](../images/workflow/editor-typesetting-assign-proofreader.png)

All files listed under **Current galleys** will be made available to proofreaders. You can now do the following:

1. Select the proofreader.

   The list of potential proofreaders is made up of editors, the authors of the paper and any other users with the proofreader role. You can only select one proofreader, but you can add multiple assignments. If you wish to select a user who is not displayed in the list, click **Enrol a proofreader**.

   ![The Assign proofreader-page, listing the typeset files the proofreader can access and the users who can be selected as proofreader. The Enrol a proofreader-link is highlighted.](../images/workflow/editor-typesetting-enroll-proofreader.png)

2. Set a due date.

3. Provide instructions for the proofreader.

After completing this, you can optionally email the proofreader with information about their task.

Proofing assignments can still be edited before the proofreader accepts them, in case you have assigned the wrong file or set the wrong date. You can edit them using the **Actions** drop-down menu. You can change the galleys, the due date and the note to the proofreader. There is also a **Delete** button that will completely remove the assignment, though information is retained in Janeway's logs.

### Reviewing a proofing task

Once proofreaders have finished their task, you can review their feedback and any uploaded annotated documents by clicking **Manage** on the proofreader assignment.

The review page lists the galleys that have been proofed and displays the proofreader's feedback. If the proofreader uploaded an annotated document, you can also view it on this page.

If no further corrections are needed, you can click **Complete typesetting** under **Actions** to finish typesetting and move the article to prepublication.

If you require corrections, click **Request corrections**.

![The typesetting page, with the Request corrections button highlighted.](../images/workflow/editor-typesetting-choice.png)

### Requesting corrections

You can now assign a typesetter to correct issues that were flagged in proofing, as outlined in [Assigning a typesetter](#assigning-a-typesetter). In addition to the previous steps, you can now also do the following:

- Provide the typesetter with an annotated document, if one was provided.
- Select the galleys that require corrections.
- Share feedback from the proofreader(s).

> [!TIP]
> When requesting corrections, it is recommended to specify the corrections in the notes to the typesetter in addition to what the proofreaders have provided, especially in cases where proofreaders request contradictory corrections.

## Managing typesetting files

Once typeset files are uploaded into Janeway, they become manageable within the system. To manage a typeset file, click the <!-- ../../support/images/edit-icon.png --> **Edit** icon next to it.

![The Current galleys block, with the Edit-buttons highlighted.](../images/workflow/editor-typesetting-edit-galley.png)

On this page, you can do the following:

- Replace the typeset file; the old file will be retained in the file history.
- Edit the file label.
- (Un)mark the file as public.
- [Manage image files](#image-and-figure-files).
- [Manage CSS files](#css-file).
- [Manage XSL files](#xsl-file).

### Image and figure files

Janeway scans uploaded HTML and XML files for graphic, figure and img tags. If no image file matches a tag, Janeway shows a missing image warning on the main typesetting page. You can load up images against a typeset file by clicking **Edit** on the typeset file and scrolling to the **Image files** section.

For each missing image file, Janeway will present you with a block where you can either upload a new image file or select an existing one from the images already linked to the article.

![The Image files page, with the Image upload-block highlighted.](../images/workflow/editor-typesetting-imagefiles-image.png)

> [!TIP]
> For typeset files with a large number of images, you can also create a ZIP file containing all the images and upload it using the ZIP uploader. Janeway will match the images against the tags in the typeset files. Make sure the image names and file types exactly match those in the typeset file.
>
> ![The Image files block for a typeset file, listing uploaded figure images. The Upload zip file-section, with a link to the Zip uploader, is highlighted.](../images/workflow/editor-typesetting-imagefiles-zipfile.png)

## Advanced styling

This section is for advanced users who are comfortable with CSS and XSL. If a journal has special styling requirements that you can't meet yourself, contact your publisher or system administrator.

### CSS file

If a given article requires special styling, you can upload a CSS file alongside it and Janeway will output it on the article page.

> [!WARNING]
> The CSS uploaded here must only target elements inside the \<article\> block. Otherwise it could break general styling of the site.

### XSL file

Janeway's XSL Transformation process uses a version-controlled XSL (Extensible Stylesheet Language) file. When you upload a JATS XML file to Janeway it marks the file as using the current XSL file. This means that when changes to the XSL file only affect future files uploaded and not any back content.

> [!WARNING]
> Changing an XML file's XSL may cause it to render differently. Only do this _before_ sending the file for proofreading.

## Finishing up

When the galleys are ready and no further corrections or proofreading are needed, you can complete the typesetting stage:

1. Under **Actions**, click **Complete typesetting**.
2. Check the message in the window that opens, then click **Complete**.

If you use the standard workflow, the article moves to pre-publication. If typesetting is the last stage in your journal's workflow, completing it ends the workflow.

> [!WARNING]
> If any typesetting or proofreading tasks are still open, Janeway lists them in the window before you complete the stage. Completing the stage cancels these tasks and notifies the people assigned to them.

**Previous stage:** [Copyediting](./editor-guide-to-copyediting.md).
**Next stage:** [Pre-publication](./editor-guide-to-prepub.md).
**Optional:** [Typesetting with Pandoc](./editor-guide-to-typesetting-with-pandoc.md).
