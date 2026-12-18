# Checking similarity

You can check submitted files for similarity with published work, using iThenticate from Turnitin. Crossref also offers iThenticate to its members as [Similarity Check](https://www.crossref.org/services/similarity-check/).

Janeway connects to iThenticate through the Turnitin plugin. You send a file from the editorial workflow, and Janeway shows the similarity score and a link to the full report. The plugin works with Janeway 1.7 and later. See the [Turnitin plugin](../plugins/turnitin.md) page for details.

Janeway versions before 1.9 also include a built-in iThenticate integration, which does not require the plugin but only accesses an older version of iThenticate. If your similarity checking setup pre-dates October 2026, manage your configuration details via the built-in Crosscheck settings.

## Built-in Crosscheck settings

Janeway versions before 1.9 include a built-in iThenticate integration. You set it up from **Crosscheck Settings** in the manager. The Turnitin plugin doesn't use these settings. If you use the plugin, leave them blank.

The settings are:

- **Enable Crosscheck**  
  Adds a **Similarity Check** column to the files on the **Unassigned** page, so that editors can send files and view reports.

- **Username for crosscheck/ithenticate**  
  Your iThenticate username.

- **Password for crosscheck/ithenticate**  
  Your iThenticate password.

Janeway only sends files to iThenticate when you enter both the username and the password.
