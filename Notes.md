### Filtering Specs ###
Specs for the en.wiki table dumps after removing all namespaces which are not '0'.

**pagelinks**  
Total: 16,169,206 [1]  
Non-existing page titles: 3,999,678 [2]  
12,169,528 - Existing page titles  
Page Links from IDs which are redirects: 1,809,245 [3]  


[1] Total pagelinks after removing  namespace != 0  
[2] Page titles that do not exist in `page` or `redirects` tables, these are most likely deleted or foreign wiki pages  
[3] All `pagelinks from IDs` exist in `page` or `redirects`  

**redirects**
8,209,710 - Total  
131,227 - IDs not in `page`  
183 - Titles not in page  

**page**
13,607,098 - Total
5,528,615 - Correct pages (correct title/page ID)



### Valid Wiki Variables ### 
`redirects` - redirect_title