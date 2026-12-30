# List Match

[Open List Match](https://electronicguy97.github.io/listmatch/) · [한국어](README.ko.md)

Paste two lists, one item per line, or choose **Try an example**. To find missing submissions, put the expected IDs in A and the submitted IDs in B. **A only** shows who is missing.

- Paste a single spreadsheet column without its heading. Blank lines are skipped. A tab can mean you copied several columns. Each line still counts as one item.
- **In both** shows shared entries. **Duplicates** shows entries repeated within either list. The totals count distinct items. The table shows how many times each one occurs in A and B.
- Matching is exact by default. Leading zeros matter. Even identical-looking text can use different Unicode sequences. If you ignore outer spaces or case, check **Review merged spellings** for variants.
- **Copy results** copies one original line per distinct item across all pages of the selected view, in first-seen order. It leaves out the counts. If copying fails, copy the selected text manually. Check the source before pasting into a spreadsheet, which can interpret text as formulas or numbers.

## Offline use and privacy

Open [index.html](index.html) on GitHub, choose **Download raw file** and open the saved file in a modern browser. No installation is needed.

The hosted page loads from GitHub Pages. The app compares lists in browser memory without uploading or saving them. It never reads the clipboard automatically and writes only when you choose **Copy results**.
