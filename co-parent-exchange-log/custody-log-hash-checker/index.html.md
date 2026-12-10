# Custody Log CSV Hash Checker (SHA-256)

> Check whether an exported custody log CSV still matches the SHA-256 line printed in it. Paste the file and compare the body hash.

- Web: https://apps.schimpf.es/co-parent-exchange-log/custody-log-hash-checker/
- App: Exchange Log: Custody Log, https://apps.schimpf.es/co-parent-exchange-log/index.md
## How the check works

Every CSV export from the Exchange Log custody log ends with comment lines that start with #. One of them reads Body SHA-256 followed by 64 hex characters. That value is the SHA-256 hash of all text above the first line that starts with # Range.

The checker repeats the same steps in your browser:

- It cuts the pasted text at the first line that starts with # Range.
- It hashes everything above that line, including the header row and the final line break.
- It reads the Body SHA-256 line, or the hash you typed in the second field, and compares the two.

The PDF report prints the same records hash, so you can type it from the PDF to check a CSV of the same date range.

Nothing leaves the page. A script on the page works out the hash locally.

## Worked example

SHA-256 is defined in NIST FIPS 180-4 (Secure Hash Standard, 2015). That document's test vector is the three letters abc, which hash to:

ba7816bf 8f01cfea 414140de 5dae2223 b00361a3 96177a9c b410ff61 f20015ad

Change one letter and the whole value changes. In a CSV, changing a row from 12 minutes late to 21 minutes late gives a different Body SHA-256, and the checker shows a mismatch.

The prefilled text is a short sample with no Body SHA-256 line, so the result shows the computed hash and says nothing was compared. Paste a real export to get a match or a mismatch.

## What a match means

A match shows that the text above the # Range line is the text the app hashed when it created the file. Spreadsheet programs that re-save a CSV often change quotes, dates or line breaks, which also gives a mismatch. Check the file before you open it in one.

## What the calculator leaves out

The calculator does not check the chain head. In the app, every saved revision of every entry is linked to the one before it, and the app can verify that whole chain against the stored entries and photos. The export also carries the chain head in a # Chain head line, which the checker does not test.

An interactive calculator is on the web page: https://apps.schimpf.es/co-parent-exchange-log/custody-log-hash-checker/
