# SEPRO MG Navigator

A search tool that helps staff find the right Material Group and GL Account when raising a purchase requisition (PR).

**This is a portfolio demo. All records, codes and accounts in it are dummy data.** It is not an official Sarawak Energy service.

## Features

- **Find:** describe a purchase in plain words, or type a code, and get ranked matches with the best one marked.
- **Narrow:** tap suggested keyword chips to filter the results.
- **Compare:** view up to three material groups side by side.
- **Copy:** copy a Material Group, GL Account or reviewer summary in one click.
- **Import and export:** load CSV or XML records, review the differences before overriding, and export to CSV.

## Try it

1. Search for `cloud licence renewal`.
2. Tick two or three rows and open **Compare**.
3. Open **Settings** and switch the data source to **Demo** for the full set of 30 dummy records.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

## How it works

The app is one self-contained HTML file with React, fonts and icons embedded. It has no backend. Imported records and settings are kept in the browser's local storage.
