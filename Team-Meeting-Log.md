## Team Meeting 5/27
Question for Nic: Explain the difference between element and term identifier in DC. 
How do we put contact info in a metadata record? How are vcards transferred between applications? 
What are your comments on the GitBook document? 
Do you want a presentation? 


## Team Meeting 5/20
Question: Let's talk a little about versioning. 
Can DOI be version control? 
Christy is going to write up her ingestion process for VT. 
Andrew is going to write up another ingestion example.
We are going to put several sample datasets in the Github. 

Tuesday meeting with Nic...Metadata needs and schema and licensing look pretty complete. 
Question about Versioning, DOI, When you mint a doi, you pick a vendor, usually datacite. Fill a metadataprofile for the data, mint the doi, up to us to maintain what it points at. Reconciliation service will go hit your Dois and mke sure they resolve to something...if it can't it pings you. Versioning can mint a new doi, or you can point the existing doi at the new thing. If you want to be able to see both things, you get a new doi. 

DOI providers give you the choice to choose your own doi. Should you embed semantics in the doi. Nic says there should be no meaning in the identifier, semantically agnostic.

Contingency planning: does it set up for failure or make it more secure. Consortia agree to LOCKSS principle, and agree to safeguard others' data if they fail. 
[ANDS](https://www.ands.org.au/working-with-data/data-management/data-versioning)

[Zenodo](https://blog.zenodo.org/2017/05/30/doi-versioning-launched/)

In ingestion/curation section consider putting some of the steps we will take to tidy the data, how will we handle the data dictionary. 
Don't do much more on the schema. 
Try to have a solid draft of all the sections. 

Metadata element for contact? 
## Team Meeting 5/13
Finishing up metadata terms. 
Andrew is going to finish up the architecture. 
Lily is going to write an ingest protocol by the end of the week. Christy will try to ingest VT data over the weekend and troubleshoot the protocol. 
Christy will synthesize the two documents into Flattened Fauna User Guide. 
Still to do: metadata mock up for a dataset. 

## Team Meeting 5/6
**What we've decided:** We might clean the metadata, documentation at the document level, will educate the depositor on how to clean the data best, Will only check the validity of the required data. 

**What we're working on:** Christy will write up advice on the VT data, which is bad. Lily is doing a lot of data cleaning. Andrew got data from Carolina Herp. They don't send records to control citations and for protected species protection. We can list metadata for it. He cleaned another three datasets.  

File naming structure—Lily is working on this. What file types? Any XL, CSV, tab delimited, No shape files, 

Finalize required variable list—Christy will look at DwC again. Is there capacity to include all variables? (Police report data won't be able to be visited.)

**For Tuesday's Meeting:** Clarify the deliverable and what the protocol is compared to the report. What is enough and what is too much? 

Get advice on how to deal with required metadata, vs. optional. Scope of metadata that we control. 

**Still working on these tasks:**
Data dictionary template with terms/variables

Finalize metadata terms/schema

Prioritize metadata terms (not the same as variables?)

**Notes from meeting with Nic**
How far to go with metadata--Is this mediated deposit? Yes. Answer, it depends on what responsibility do we want to take? One option, is that metadata describing a dataset follows DwC metadata, so we could provide guidance and require them to follow DwC. Link to terms. Show a simple table. Law enforcement included. Include core elements and optional elements depending on data type. Format, data range, creator, rights, institutional owner. Example of requirements. Variables should align with the standard we expect. If not, if there are extra variables, or composite in nature, WE would need to decide whether to ingest that data, and what the value of that would be. Help us understand what about that dataset would connect to other data sets. Onus on curators over depositors, want to (XML validated DwC, they would likely do it wrong. So set them up for success, but we need to do the packaging. Impossible to reverse engineer. What can we expect stakeholders to give us, and what do we want to collect at the point of handoff that will allow us to work with data in a meaningful way. Look at different resources, think about what it would take to ingest. 

The written report is more like the product we could give our users, the "presentation" would be a brief reflection about what we got from the project. 
Clean data, with a metadata record, normalized data, "proof of concept." Dataverse isn't really worth it. 

Exercise for metadata application profile week, week 7, asking to attend to what might be a set of elements used for the collection and then the things additional to that. What's relevant to our work is that drawing on namespaces, def of standard that live on the wb. ex UR: string for DCMI author. Map each element in our schema to an element that exists in standard format. NW can help us think through creating a namespace. 

EML has an encoding standard beside its at value pair definitions EML more comprehensive. DwC will have more generic defs mapped to a namespace that stand for higher level concepts. Implementation of one DwC record could take many different encodings, JSON or XLML. JSON would be easier. Both are written for item and collection level occurrence. Ex one species record. Computing against metadata vs computing against data (where data would be the specimin). 

**Post meeting with Nic notes:** Let's clean data, write a protocol, and then clean data based on our protocol. 
Andrew mentions types of data, specific and incidental, and then metadata. 
Lily mentions that some datasets are species specific and some are roadkill specific. 

## Team meeting 4/30
**Meeting with Nic**

Nic suggested we find some more datasets to characterize for our repository, create detailed data dictionaries for them, and mentioned something called a (something, something application--this is written down somewhere in my notes TBD). 

We discussed repository infrastructures and decided that CKAN (despite limited extensibility) would probably be the one we choose. Christy brought up that our project is somewhat analogous to the example repository which also chose to use CKAN. Fedora requires too much development. Nic recommended Dataverse and that we might try to set up a sample Dataverse to be hosted by Harvard. This still needs to be discussed pointedly by the group.

**Team Meeting**

We all chose databases to explore and create dictionaries for. These data dictionaries are meant to inform our procedure, expand our conception of use cases, and help us to create our dictionary of terms for our repository's user guide. 

---------correct if wrong--------

**Christy:** CROS, Maine 

**Andrew:** Adventure Scientists, Herp database

**Lillian:** Cinci, Colorado Cougar

**User Stories**

Our user stories are quite good and we have at least one quotation from each designated user group. 

## Team meeting 4/23
Nic's comments: (note I don't know exactly what all of these mean, I'm recording what I wrote during the meeting). 
A good direction for this project will be to "replicate" the example of the recycling repository. 
-metadata schema
-expectations for future ingestion
We will need to make choices, how to write a protocol for "everybody." 
In considering use cases, take a step from people to the activities they are doing. 

Next steps: 
Collect 5-10 datasets, list the variables and practices. 
Create a best practice document with what is required and optional for all the examined datasets
Trace the data into published literature to find how it is used. 
Use the multistate report as a baseline, what has changed with technology and participants since 2007? 

Meetings: 
Tuesdays at 3pm on Zoom. Lily will send out an invite (i think?)