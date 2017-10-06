# Pages Connections Count
This page describes how this script works and provides instructions on how to use it.

### What This Script Does
Displays the top 500 pages with the most connections in the `page_links` table.

### Instructions
1. Run the query.  No configuration required.

### How the Script Works
1. Search `wikimap.pages` and sort the pages by the total number of connections they have with other pages
     - i.e. If the page 'Batman' links to 40 pages and 200 pages link to 'Batman', then 'Batman' will have 240 connections
2. Only show the 500 pages with the most connections