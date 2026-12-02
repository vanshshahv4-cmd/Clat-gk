# CLAT GK Hub

A dark-themed CLAT GK PDF library prototype.

## Run it
Open `index.html` in a recent version of Chrome or another modern browser.

## Add your PDFs
Tap **Add PDFs** and select multiple PDF files. The library stores the PDFs in this browser on this device using IndexedDB. It supports search, topic filters, bookmarks, an embedded PDF reader, and exporting a library list.

## Important storage limitation
This is a front-end prototype. PDFs added through the upload button are stored only in the browser/device where they were added. They are **not uploaded to the public website** and will not appear for other visitors or on another device. Browser storage can also be cleared by the user/browser.

## About the linked Google Drive folder
The header includes a shortcut to the Google Drive folder supplied for this project. A Drive folder URL by itself does not give this static website permission to list or download its contents.

## To make PDFs public for every visitor
The next build step is to connect a real backend, such as Supabase Storage, and add administrator authentication and upload permissions. Do not publish service-role keys in front-end code. Keep the PDFs in storage and let the website read only the intended public files.
