# Master SQL
This page describes how Master SQL works and provides instructions on how to use it.

### Instructions
1. Specify the `page_id` (AKA `T0`) of the article you want to find connections
   - This `page_id` will go on all lines with the comment _ENTER T0 ID HERE_
2. Run the query

### How the Script Works
1. Search the `wikimap.page_connections` to find all `T0->T1` connections
2. Search the `wikimap.page_connections` table again via a _LEFT JOIN_, this time to find all the `T1->T2` connections
3. Only keep connections where `T0->T2` is TRUE
    - i.e. `T0->T1` = `T1->T2` (`T0` is linked to a page_id that `T1` is also linked to)
4. Get the 'Title' and 'Total Links' for each `T0` and `T1` and display the results