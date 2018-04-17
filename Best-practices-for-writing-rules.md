#### Don't base rules on the order of elements on the page
Rules should **never** be based on the order of elements on the page (unless you control the order, for example in a file server where you can explicitly order).

Here are some examples of dos and donts for CSS selectors.
- **Do:** `table tr td:contains('Windows 64-bit') ~ td:contains('Download') a`: This would select the link in a column with the text Download in a row with the text Windows 64-bit.
- **Don't:** `table tr:nth-child(5) td:nth-child(3) a`: This would silently return the wrong link if the table ordering changes.
- **Do:** `.download-links a[href$='.exe']:contains('64-bit')`: This would select the download link which has an extension of .exe and contains the text 64-bit.
- **Don't:** `.download-links a`: This would select the first link in the class download-links, but what guarantees that this is the right one?

#### Don't use regexps for download links unless you absolutely have to
Using regexps for download links can break easily. Better options are to use the HTML extractors or to use a Template extractor.