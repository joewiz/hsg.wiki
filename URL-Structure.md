## hsg2

The structure of the current site (circa June 2015), drawn from `/db/cms/apps/site-structure/data/history.state.gov`.  Please also note that we maintain a set of lists of "retired URLs" with redirects to current URLs; these can be found at `/db/cms/apps/site-structure/retired-urls`.

* /about/
  * contact-us
  * faq/
    * {faqs.xml section id}
  * the-historian
  * hac/
    * {hac.xml section id}
  * recent-publications
* /api/
  * v1/
    * catalog
    * all
    * recent
    * browse
    * search
* /conferences/
  * {conference xml basename}/
    * {conference xml section id}
* /countries/
  * all
  * {country xml basename}
  * issues/
    * {issues xml basename}
  * archives/
    * all
    * {archives xml basename}
* /departmenthistory/
  * short-history/
    * {short history xml section id}
  * buildings/
    * {buildings xml section id}
  * people/
    * secretaries
    * principals-chiefs
    * by-name/
      * {letter, a-z}
    * by-year/
      * {year, yyyy}
    * chiefs-of-mission/
      * by-country
      * by-organization
      * {org mission id}
      * {country id}
    * principalofficers/
      * {principal officer role id}
    * {person id}
  * travels/
    * secretary/
      * {country id}
      * {person id}
    * president/
      * {country id}
      * {president id}
  * visits/
    * {country id}
    * {year, yyyy}
  * wwi
* /developer/
  * catalog
* /education/
  * modules/
    * {module xml basename}
* /gallery/
  * {gallery collection name}
* /historicaldocuments/
  * about-frus
  * other-electronic-resources
  * pre-1861/
    * serial-set/
      * browse
      * all
  * status-of-the-series
  * citing-frus
  * {administration id}
  * {id of published volume}/
    * {volume xml section id}
  * {id of volume under preparation}
  * volume-title-search
  * guide-to-sources-on-vietnam-1969-1975
  * ebooks
  * frus-history/
    * {frus-history xml section id}
    * documents/
      * {document xml basename}
    * events
    * images
    * research/
      * {frus150 blog xml basename}
* /milestones/
  * all
  * {milestone xml basename}
    * {milestone xml section id}
* /open/
  * frus-metadata
  * frus-metadata.xml
  * frus-latest
  * frus-latest.xml
* /search/
  * select-volumes
  * tips
* /tags/
  * all
  * {taxonomy xml id}
* /topics
* /whatshappening/
  * conferences/
    * {conference xml basename}
  * recent-publications

Also, `controller.xql` adds direct handling for certain services/files:

* robots.txt
* opensearch.xml
* /services/
  * memory
  * log
  * volumes
  * snapshot
  * volume-ids
  * volume-images
  * check-state-id
  * check-person-id
  * twitter

## Proposed changes/additions to hsg3

Principles:

* make as many datasets as possible browsable using RESTful principles
* avoid the overloading, overnesting of url spaces; flatten where possible

### gsh (places?)

* /territories/
* /posts/
* /locales/
* /regions/

### metagrid

* /people/

### blog, social media

* /blog/
* /twitter/
* /tumblr/ (retire once tumblr content all reintegrated)

### homepage

* carousel entries (image + announcement)
* links to selected resources

### sitewide menu

* /sitemap

### publications

* /volumes/ or /frus/
  * (somehow unify FRUS volume metadata & TEI)

### other datasets

* /presidents
* /states
* /organizations
  * (at least DOS bureaus and offices)
* /consular-cards
* /glossary
  * (terms & abbreviations)

### intranet apps

* /guides/
  * (frus, ps/sp style guide)
* /history-mailbox/
* /policy-studies-archive/