# ERRC Donor List Combiner

Combine yearly donor lists in one Excel workbook with a column for each year.

**Use it here: https://aastro444.github.io/errc-donor-list-combiner/**

1. Open the [combiner](https://aastro444.github.io/errc-donor-list-combiner/) and choose or drop in your Excel or CSV files. Check each year, row count and total.
2. Use **Columns** to correct any headings. Select **Postal address** for each part of a mailing address and **Email** for dedicated email columns. The combiner also extracts email addresses from postal fields.
3. Under **Review name matches**, compare the names, addresses, years and amounts. Choose **Merge donors** or **Keep separate**, then **Next pair**. Use the numbered buttons to revisit a decision. **Clear choice** returns a pair to pending.
4. Check the contact details, then select **Make the Excel file**. You can export at any time. Pending pairs stay separate.

## How matching works

Matching ignores capitalization, punctuation and extra spaces and treats “&” as “and”. Names that match under these rules share a row. Other name variations need approval. A shared address alone can mean two people in the same household. Check the source rows before merging.

The **Donors** sheet uses the latest name, the newest available postal address, a previous address when available and a separate email column. Gifts for the same donor in the same year are added together.

The **Review** sheet records name decisions, pending pairs, missing postal addresses, contact differences and source issues. Filter the Status column to see what needs attention. Account numbers link the sheets within this export and can change on the next export. To change a decision, return to the combiner and export again.

Decisions last for the current set of files. Changing files, years or column mappings resets them. Reloading or closing the page clears the session.

## File tips

- One list per year. A file with one sheet per year works too.
- Export Numbers and Google Sheets lists to Excel first.
- For a password-protected file, save a separate unprotected copy first.

The files are read in your browser. Nothing is uploaded, and the originals stay unchanged. Both sheets contain private donor information. Keep donor files out of this repository.

To use it without internet, download `index.html` and double-click it.
