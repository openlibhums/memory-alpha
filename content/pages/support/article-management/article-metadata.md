# Article metadata

There are several ways to access and edit an article's metadata in Janeway, depending on whether the article has been published. For more general information on metadata, see: [Metadata on Janeway](../guides/metadata-on-janeway.md).

## Finding article metadata

### Unpublished articles

For articles that are in progress (that is, beyond the unassigned stage), you can access metadata in two ways.

Using the **Actions panel:** scroll to the bottom-right corner of the article page and select **View metadata**.

![The Actions panel on an article page, with View Metadata highlighted.](../images/view-metadata.png)

Using the workflow bar:

1. Go to the article page within the workflow.
2. Click **Logs, docs and more** on the right-hand side of the blue workflow progress bar.
3. Select one of the following:
   - **Article archive** to view the metadata.
   - **Edit metadata** to edit it.
   - **Edit author metadata** to edit the author metadata.

![Logs, docs and more menu open, showing Article archive, Edit metadata, and Edit author metadata options](../images/logs-docs-metadata.png)

### Published articles

1. Find the published article on the journal front end.
2. Click the **Account** drop-down menu in the top-right corner (make sure you are logged in).
3. Click **Edit article**. This opens the **Article archive** page.

   ![Account drop-down menu on the journal front end, showing the Edit article option](../images/front-end-metadata.png)

4. From the **Article archive** page, you can:
   - Click **Edit publication information**.
   - Click **Edit metadata**.
   - Scroll to the author section and click **Edit author metadata**.

   Alternatively, click **Logs, docs and more** to access these options from the drop-down menu.

## Editing metadata

![Logs, documents and more drop-down menu open, showing the Article archive and Edit metadata options](../images/logs-edit-metadata.png)

The first block of the **Article archive** page lists most of the article's metadata. Click **Edit**.

![Top of the article archive page, with the Edit button highlighted](../images/article-archive-edit-metadata.png)

This opens the **Edit metadata** page, where you can update the article's title, abstract, and other fields.

![Edit metadata page, displaying the title and abstract fields](../images/edit-metadata.png)

Scroll down and click **Update metadata** to save your changes.

![Update metadata button at the bottom of the Edit metadata page](../images/update-metadata.png)

Below the article metadata block, you can also edit author metadata and funder information.

## Identifiers

Janeway can mint [Crossref](../identifiers/crossref-article-doi.md) and [DataCite](../plugins/datacite.md) DOIs and, if working with data imported from other platforms, can also maintain existing publisher IDs such as an OJS ID. Identifiers can be managed on an individual basis or, for Crossref DOIs, in bulk.

Identifiers associated with an article can be found through **Identifiers** under **Logs, documents and more**.

![The identifiers page, displaying a list of identifiers associated with the article, including a DOI, OJS ID, and DOAJ ID. For DOIs, there are options to register, poll, deposit, and view the response XML. Delete buttons are available for all identifiers.](../images/article-identifiers.png)

> [!TIP]
> **Advanced:** You can also manage Crossref DOIs in bulk at the journal level as an editor (and at the press level as a staff user) using the DOI Manager.

> [!NOTE]
> **Advanced:** DataCite DOIs do not appear on the identifiers page and must be managed through the [DataCite plugin](../plugins/datacite.md).

See also: [Identifiers](../identifiers/index.md).

## ROR

Affiliation metadata in Janeway is managed using the [Research Organization Registry](https://ror.org/). ROR assigns persistent identifiers to organizations, similar to how DOIs identify articles, ORCIDs identify people, and ISBNs identify books. This allows multiple names to be associated with a single organization, making discovery and display easier and enabling linked open data. To read more about ROR (and CRediT) on Janeway, see [Metadata on Janeway](../guides/metadata-on-janeway.md).

## Google Scholar

Google Scholar indexing is automatic. Google uses a web crawler to identify relevant materials such as articles, monographs, preprints, and reports. It takes some time for new journals to appear on Google Scholar, and for changes to existing content to show. [Google Scholar advises](https://scholar.google.com/intl/en/scholar/inclusion.html#troubleshooting) that changes may take 6–9 months to appear.

If your journal is not indexed correctly, contact support. When investigating indexing issues yourself, compare the galleys against the meta-tags in the HTML to check for discrepancies.

## Publisher notes

Publisher notes appear on the article page below the abstract and how-to-cite block. They can be used to notify readers of minor changes to a paper, such as a post-publication correction for a spelling error. Publisher notes can be edited from the **Article archive** page.
