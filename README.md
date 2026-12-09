<div align="center">

# Document & GREP Report

Explore the GREP styles and document details behind an InDesign layout.

Generate a searchable, self-contained HTML report with paragraph-style GREP rules, character formatting, expression matches, and a whole-document inventory.

[Download v1.0.2](https://github.com/JeremyLHoward/Document-and-GREP-Report/releases/latest) · [Project page](https://jeremylhoward.github.io/document-and-grep-report/)

## Showcase

Click either image to inspect it at full size. These screenshots use illustrative sample data.

</div>

[![Report overview showing summary counts and expandable document inventory sections.](docs/images/document-overview.png)](docs/images/document-overview.png)

**See the document at a glance.** Expand document setup, text and fonts, style inventory, graphics and links, hyperlinks, and visibility.

[![Searchable paragraph-style view with GREP expressions, character-style filters, match counts, and Details and Copy buttons.](docs/images/grep-style-details.png)](docs/images/grep-style-details.png)

**Inspect the rules behind the formatting.** Find expressions, compare their uses, and expand individual rules for formatting details and usage examples.

## Why I built it

GREP styles are useful until you need to understand a document you have inherited, compare expressions across paragraph styles, or explain how its automatic formatting works. Opening every style dialog makes that work slow.

Document & GREP Report brings those rules into one browser report, alongside information about the document itself. Keep it as a reference, use it during a handoff, or export the results for further inspection.

## Key features

- **Choose your paragraph styles.** Select all listed styles, only styles with GREP rules, or your own combination. Style-group paths help distinguish styles with similar names.
- **Inspect GREP rules in order.** See each expression, its character style, the paragraph style’s based-on chain, and a practical set of character-formatting attributes.
- **Compare expressions across styles.** Switch between the paragraph-style view and an expression index that groups identical expression text.
- **Search, filter, and sort.** Search paragraph-style names or include expressions, character styles, and formatting. Filter by the presence of GREP rules and the character styles they use.
- **See native GREP search results.** The script searches with InDesign’s GREP engine and reports expression-match counts, locations, and up to three example excerpts per rule.
- **Inventory the whole document.** Inspect setup, fonts, overset stories and table cells, style counts, placed files and link status, hyperlink destinations, conditions, layers, and object visibility.
- **Take the results with you.** Copy expressions, export style results to CSV or JSON, export document information to CSV, or print all selected styles or filtered results.
- **Keep one report file.** The HTML includes its styles, browser code, and Barlow fonts. Open it offline without installing fonts or keeping an assets folder alongside it.

## Quick start

### Install

1. Open the [latest release](https://github.com/JeremyLHoward/Document-and-GREP-Report/releases/latest).
2. Under **Assets**, download **Document-and-GREP-Report_v1.0.2.zip** and unzip it.
3. In InDesign, open **Window > Utilities > Scripts**.
4. Right-click the **User** folder and choose **Reveal in Finder** on macOS or **Reveal in Explorer** on Windows.
5. Put `Document-and-GREP-Report_v1.0.2.jsxbin` in the **Scripts Panel** folder that opens.

Use the packaged release ZIP; it includes the compiled script, instructions, and license notices. You do not need to install the report fonts separately.

### Generate a report

1. Open the InDesign document you want to inspect.
2. Double-click **Document-and-GREP-Report_v1.0.2.jsxbin** in the Scripts panel.
3. Choose the paragraph styles to include. Use **Select All**, **Select with GREP rules**, or **Deselect All** to adjust the selection.
4. Click **Save report…** and choose a location for the HTML file.
5. Let the document inventory and GREP usage scans finish. The report opens in your default browser when possible; otherwise, open the saved HTML file yourself.

The script reads the document without changing its text or style definitions. It temporarily changes GREP search settings and script measurement units while collecting information, then attempts to restore them. If restoration fails, it alerts you.

### Explore and export

- Open **Other document information** to inspect the whole-document inventory. Its scope is independent of the paragraph styles you selected.
- Choose **Paragraph styles** to read rules in their style context, or **Expression index** to compare repeated expressions.
- Click **Details** for character formatting, match locations, and example excerpts. Click **Copy** to copy an expression.
- Use search and the sidebar filters to select paragraph styles. All rules belonging to a matching paragraph style remain visible.
- Choose **All selected styles** or **Filtered styles** before exporting CSV or JSON. **Document information CSV** exports the inventory separately.
- Choose **Print all** or **Print filtered results**. Your browser’s print dialog can also save a PDF.

## Reading the results

- **Matches describe searches.** Counts are expression matches within the exact paragraph style, rather than proof that a character style is visibly applied. Overlapping rules, manual overrides, and the final appearance are not evaluated.
- **Examples are samples.** A rule can have many matches even when only a few excerpts are shown.
- **Unavailable is different from zero.** Unsupported properties, unreadable information, and incomplete scans are labelled in the report. Cancelling either scan keeps information already collected; cancellation takes effect between collection or search operations.
- **Formatting has limits.** The report lists a practical subset of character-style attributes. Equal values on a style and its base do not establish whether a value was set locally or inherited. GREP-rule inheritance is not inferred.
- **Inventory checks have a defined scope.** Style counts include built-in styles. Repeated placements count separately. Fonts inside placed graphics are not inspected. Hyperlink checks inspect InDesign destinations without contacting external websites.
- **Review reports before sharing.** Reports and exports can contain document names and paths, linked filenames, and excerpts of document text.

## Requirements and compatibility

- Adobe InDesign desktop with ExtendScript support and an open document.
- Intended for macOS and Windows. A minimum InDesign version and a complete platform/version test matrix have not been established for this release.
- A current browser with JavaScript enabled to use the generated report.

Available inventory details depend on what your InDesign version exposes. Large documents and complex GREP expressions can take time to scan.

## Release contents

- `Document-and-GREP-Report_v1.0.2.jsxbin` — the compiled InDesign script
- `README.md` — installation and usage instructions
- `CHANGELOG.md` — release history
- `LICENSE` — the script’s MIT License
- `Font License.txt` — the embedded Barlow fonts’ SIL Open Font License
- `THIRD-PARTY-NOTICES.md` — font credits and licensing scope

The repository distributes the compiled JSXBIN. The editable JSX source is not included.

## Feedback

[Open an issue](https://github.com/JeremyLHoward/Document-and-GREP-Report/issues) for a problem or feature request. For a bug report, include your InDesign version, operating system, and steps to reproduce it. Review any report or sample document for private content before attaching it.

## Credits and license

Created by Jeremy Howard. The script and its documentation are distributed under the [MIT License](LICENSE).

The embedded **Barlow** and **Barlow Condensed** fonts are by Jeremy Tribby and the Barlow Project Authors. They retain their separate **SIL Open Font License 1.1**; see [Font License.txt](Font%20License.txt) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
