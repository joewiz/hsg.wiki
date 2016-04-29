use this page to capture ideas for shaping the design of hsg3

## current focus: create new shell for homepage app

* streamline url handling (motivation: performance)
* simplify page assembly (motivation: performance)
* replace Blueprint CSS with Bootstrap CSS (motivation: responsive, mobile-friendly, maintainability) 
* reduce http requests; use js and css minifiers to compress these files; automate this (motivation: speed)
* use expath app packages for development and re-distribution (by researchers, onto intranets, etc.)
* develop in public on github
* continuous integration, with test suite for key functions and load tests for each commit (jmeter)
* performance: reduce load on db by caching results of expensive queries; cache with nginx, s3

## then

### search

* search/browse: chronological vs relevance sorting, exact match vs. standard
* move away from sitewide search to section-specific search options?
* better kwic results
* use lucene 4 range indexes, explore fielded and faceted search

### cms

* user accounts
* strip current "cms" of unnecessary tools
* new app for ingesting policy studies word files

### and

* tei: access to source tei
* apply subject tags to all resources, use a tag-centric site organization, to facilitate cross-site linking of related resources
* atom feeds where possible (subscribe to custom search feeds?)
* provide sitemaps for google
* "last modified" date on all pages (internally track created, created by, last modified by)
* document the data formats used (from tei to homegrown), with schemas, procedures
* style: better attention to css definitions, print style sheet
* pdf where possible - even sitewide via FO - or at least good print friendly option
* api-driven, both internally & externally
* image database (to track image dimensions, resolution, rights)
* use svg where possible
* use triggers and jobs with setuid/setgid for routine scheduled tasks
* run “html_codesniffer” to ensure accessibility
* HSTS (HTTPS-only), run qualsys ssl labs ssl server test from security now
* use bigfoot.js instead of flaky CSS popup, e.g., marco.org
* paragraph-level permalinks (appear on hover)
* allow download of resources in different formats: .html, .xml, .txt, .md, .json (?), .pdf - or, another way around, an RESTful API for all data on the site
* zotero-friendly
* analytics everywhere, easily generated reports
* better tools to invite feedback, bug reports
* focus on dissemination: export to tapas, other repositories, bulk download options
* clarify license for data and code
* consistent prev/next buttons
* better search features, e.g., chronological sorting
* ODD for each TEI data set
* FRUS people! All people!
* overview of all data and the forms each is available in (e.g., FRUS format master inventory)
* humanstxt.org
* better HTML <head> metadata & microdata - to facilitate display of search snippets in google, facebook
* apply Google PageSpeed tips: https://developers.google.com/speed/docs/insights/EnableCompression
* multiple repositories to ease access to individual datasets, apps
* allow analytics on static downloads: pdf, ebook, etc. (see https://www.washingtonpost.com/news/wonk/wp/2014/05/08/the-solutions-to-all-our-problems-may-be-buried-in-pdfs-that-nobody-reads/)