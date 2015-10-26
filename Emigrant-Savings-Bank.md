##Project Description
<!--Brief description of project-->
Extracting and structuring the building-level mortgage records from Emigrant Savings Bank, one of the first banks to cater to new immigrants in NYC, to create a dataset of financial information about the landholding and financial patterns of new NYC immigrants in the second half of the 19th century and augment our building-level understanding of places in NYC.

##Documents
<!--Examples of the documents (showing the range and what we are collecting)-->
The documents fueling this project are the Bond and Mortgage Record Books from the [Emigrant Savings Bank Records](http://archives.nypl.org/mss/925) housed in NYPL's Archives and Manuscripts division. The detailed [finding aid](http://archives.nypl.org/uploads/documents/documentation/collection_1837_mss925-extra.pdf) contains additional information on this unique and important collection. While a portion of Bank's records have been digitized and poured over by generations of genealogists, the real estate materials appear to be largely unknown and underutilized. These include, most notably,  mortgage and bond records: loans taken out (we suspect mostly by relatively new immigrants) to buy properties and to mortgage existing real estate (an essential step in moving up through New York's economic strata). The goal of our project is to digitize and share these records, and to engage public volunteers in opening up the data they contain. We believe this data will be of great interest and utility to family historians and genealogists, as well as scholars studying New York's economic and social history.

##Data
<!--A brief outline of the data we are collecting (potentially with supporting image clippings) also mention subject groups-->
The documents are grouped by the ten volumes of record books. Volunteers can explore the materials this way or simply dive in.
<!--insert snippet about grouping subjects?-->

There are four different templates used in these records, but we've standardized the information being gathered from each. The data being captured are:  

* Record Date  
* Record Number  
* Mortgager Name  
* Street Address  
* Amount Loaned  
* Number of Stories  
* Building Material  
* Valuation (of building, land, and/or total)  
* Building Description  
* Ground Dimensions  

##Subject Sets  
**[ Talk about choice to go multi-page versus single-page and how to define the subject-set if multi-. ]**
The Emigrant Savings Bank collection of mortgage & loan records includes 6,403 records printed two to a page. Although records occur in ascending order and feature a lot of the same names, there are few instances where a record's comprehension requires an adjacent page. As a consequence, we opted to organize the records as single-page documents: Each subject-set contains a single subject. This choice means users of the app will be presented with a single page at a time without the ability to browse adjacent pages.

##Groups
<!--Scribe allows for groupings of documents. Note decisions around intellectual or material grouping -->
Although there's quite a bit known about this collection as a whole, we didn't find any page-level metadata on which to group the pages meaningfully. We considered grouping pages by era but 1) that would require a bit of manual sifting, and 2) grouping by year felt like an arbitrary division. Although the archival collection is organized by the 6 original ledger books, this also felt arbitrary. Thus, we organized the subjects under a single nameless group comprising the entirety of the collection. This choice means the user will not be given the option to restrict his/her browsing to subjects of a specific category and will not be presented with those categories on the homepage.

#Config
<!--How we configured the project to accomplish #3 (includes snippets of config code, plus explanations of why we did that vs. another way if applicable)--> 

##Mark Workflow
<!--Note decisions about mark tools, branches if offered.-->
Although the end goal of the Emigrant project is data extraction, it's important to record the locations of the 8 fields transcribed. Two loan records occur per sheet. When acting on the collected data at the end of the project, it will be important to distinguish a name transcribed in the upper half of a page from a name transcribed in a lower half of a page since these correspond to different records. 

All 8 fields use the same rectangle marking tool. The rectangle tool requires a little extra effort over using the point tool but has the benefit that the area of interest is visually highlighted in the Transcribe workflow, which focuses the transcription task.

Thanks to the uniformity of the these documents, the Mark workflow is pretty flat. There's pretty much a single set of fields we expect to appear on all documents, so our Mark workflow doesn't include questions to narrow these choices or other branching logic.

### Transcribe Workflow
The Transcribe workflow consists of a single text transcription task for each of the 8 mark-able fields. Here again the workflow is pretty flat: Each mark type corresponds to a single task with no follow-up tasks. All fields prompt for a single text transcription with the exception of "Valuation" and "Dimension and Description", which present two fields each simultaneously via the `composite` tool.

Each task in the Transcribe workflow generates a distinct subject type corresponding to a task in the Verify workflow. Since these subjects are bound for the Verify workflow, we select the 'collect-unique' generation method, which gathers the unique transcriptions for each field into a single new subject. We set `generates_subjects_after` to 3 to ensure at least 3 people submit a transcription before the result is activated in Verify. Note that if there is no disagreement between the 3 transcriptions, the subject will obtain 'complete' status immediately and not appear in Verify.

### Verify Workflow
We chose to configure a Verify workflow because we anticipate lots of transcription disagreement due to the dense, stylish handwriting in some of the documents. We specify `generates_subjects_after` 3 and `generates_subjects_agreement` 0.75 to indicate that we'll start tallying votes after the 3rd vote and that we require at least 75% agreement. As in Transcribe, if 10 votes are cast without consensus, we consider the subject contentious and mark it as such, which takes it out of the pool. If, before the 10th person, the crowd manages to promote a transcription 75% of the time, that subject is marked 'complete' and no longer voted on.

These numbers are somewhat arbitrary but represent in rough terms the kind of overlap we think is necessary to generate trustworthy data.


