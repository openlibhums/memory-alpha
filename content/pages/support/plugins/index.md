# Plugins available on Janeway

## [VAC (Voluntary Author Contributions)](./apc.md)

This plugin allows for tracking of VACs (Voluntary Author Contributions). It, however, does **not** enforce APCs (Article Processing Charges). It never blocks publication of an article. Instead, it allows editors to track submissions and their linked VACs and VAC waivers. It will also track whether a VAC has been paid.

VACs can be assigned to specific journal sections/article types. When manuscripts are submitted to these sections, the author is able to request a VAC waiver if required. This plugin does not affect the publishing workflow in any way.

## [Hypothes.is (annotation)](./annotator-plugins.md)

This plugin supports the [Hypothes.is](https://web.hypothes.is/) annotator. It enables users to annotate articles. The Hypothes.is plugin will show in the top-right corner of the web browser from where it can be opened / collapsed.

## [Back content import](./migrations-overview.md)

This plugin imports previously published content into Janeway without going through the full workflow. This is similar to 'Quick submit' on OJS. Contact your system administrator to install this.

## [Bepress migration](./migrations-overview.md)

This plugin imports content from [Bepress](https://bepress.com/) into Janeway. It is used for migrations between platforms.

## [Books / Multimedia](./books.md)

This plugin enables the publication of eBooks as well as other multimedia files such as music on Janeway. It includes access metrics and content can be organized in collections.

## CLOCKSS

This plugin sends content to [CLOCKSS](https://clockss.org/) for archiving purposes.

More details on the [CLOCKSS plugin](clockss.md).

## [Commissions](./commission.md)

This plugin enables journals to commission articles from authors. If there is an existing agreement between the editor(s) and author(s), the editor can create the submission (and metadata) and send an invitation to the author. The author can then upload the manuscript.

## [Consortial billing](./consortial-billing.md)

This plugin helps you manage supporter records for a diamond OA funding model. You can set currencies, billing agents, and institution sizes, calculate bands using GNI per capita, and create and edit supporter records and contacts.

## [Custom CSS styling](./custom-styling.md)

This plugin enables customizable CSS for the press website. You can add stylesheets for single journals, add them at press level or combine both. It also works with repositories.

## DataCite

This plugin enables minting DOIs through [DataCite](https://datacite.org/) and sending metadata to DataCite.

More details on the [DataCite plugin](datacite.md).

## DOAJ

This plugin sends metadata to the [Directory of Open Access Journals DOAJ](https://doaj.org/) and can load metadata through the API.

More details on the [DOAJ plugin](doaj.md).

## [EPrints migration](./migrations-overview.md)

This plugin imports content from [EPrints](https://www.eprints.org/uk/) into Janeway. It is used for migrations between platforms.

## Exports (Janeway integrator)

This plugin is used if Janeway is only used for part of the workflow. This is most common when Janeway is used up to the prepublication stage, after which the articles are exported to another platform for publication. Contact your system administrator to install this.

## [Imports](./imports-plugin.md)

This plugin can be used to import articles, metadata and editorial teams into Janeway. It can also export all of these as CSV files. Additionally, this can be used to batch edit metadata by exporting it, editing the CSV and reuploading it.

## [Ingenta migration](./migrations-overview.md)

This plugin imports content from [Ingenta](https://www.ingenta.com/) into Janeway. It is used for migrations between platforms.

## Preprints

<!-- What should be linked here, Andy?-->

This plugin integrates the Janeway repository platform and journal platform. It allows Janeway to create a preprint in the repository from a manuscript file on the journal platform. Multiple versions of the preprint can be created and peer reviews can be included if needed. All of the aforementioned can be linked to the published manuscript.

## Liquid XSLT

This plugin lets you edit XSLT on Janeway and see the effects on articles. Without this plugin, you can still upload XSLT. Contact your system administrator to install this.

## Library of Congress

This plugin sends metadata to the [Library of Congress](https://www.loc.gov/) for archiving purposes.

More details on the [Library of Congress plugin](library-of-congress.md).

## [Pandoc](./pandoc.md)

This plugin enables the use of [Pandoc](https://pandoc.org/) for 'typesetting'. Manuscript files can be converted into HTML or PDF using Pandoc in the place of using a typesetter.

## Portico

This plugin sends content to [Portico](https://www.portico.org/) for archiving purposes.

More details on the [Portico plugin](portico.md).

## [Production transporter (FTP)](./production-transporter.md)

This plugin is used to export articles to FTP servers. You can set it up with information on what FTP endpoint to use to then transfer files. This is commonly used to archive through FTP servers.

## [Reporting](../analytics/reporting.md)

This plugin enables statistics and metrics to be calculated and displayed within Janeway.

## Scripts

This plugin is part of the developer tools. It supports production scripts to fix issues and makes them reusable.

## Typesetting

This plugin enables the typesetting stage within Janeway. This plugin is recommended to be installed by default from versions 1.5 to 1.7. Version 1.8 merges typesetting into core and you will no longer require the plugin separately.

## Turnitin

This plugin sends submitted files to Turnitin's iThenticate service for similarity reports, and shows the results in the editorial workflow.

More details in the [similarity checker guide](../journal-management/checking-similarity.md).

## Archive

This plugin enables Janeway to be used as an archive. It allows multiple versions of an article to be present, as well as functionality for versioning or new editions. This is currently used for an online encyclopedia which periodically releases new versions.

## [OJS migration](./migrations-overview.md)

This plugin imports content from [Open Journal Systems](https://openjournalsystems.com/)(OJS) into Janeway. It is used for migrations between platforms.

## [Disqus](./annotator-plugins.md)

This plugin enables the Disqus discussion platform for journals. It is used to add a comment section feature.

> [!NOTE]
> Disqus is not GDPR compliant. If you require GDPR compliance, it is recommended to consider Hypothes.is instead.
