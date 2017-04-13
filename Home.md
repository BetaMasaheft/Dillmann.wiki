# Requirements
| ID   | Name | [Users](users) | [Priority](priority) | [Status](status) |
| ------------- | ------------- |------------- |------------- |------------- |
| DIC1| Browse and Search Dillmann in a web app | center | |done|
| [DIC2](https://github.com/SChAth/ScAthiop/wiki/DIC2)| edit Dillmanns record and save | center | |progress|
| [DIC3](https://github.com/SChAth/ScAthiop/wiki/DIC3)| Dillmann dictionary data format | center | |done|
| [DIC4](https://github.com/SChAth/ScAthiop/wiki/DIC4)| link citations in Dillmann's lexicon to text | center | |done|
| DIC5| Browse Dillmann's lexicon by citation in entry | center | |done|
| [DIC6](https://github.com/SChAth/ScAthiop/wiki/DIC6)| extract information from different languages | center | |done|

| [DIC7](DIC7)| integrate data from other dictionaries | center | ||


# Roadmap
Current steps done
* Andreas will do minimal final cleanup of the richest file currently being edited (doc? txt?)
* The official abbreviations list will be sent to clean up the current matches in the file from 22.11.2016
* Cristina might need to elaborate a new txt to get a file which has the IDS 
* Pietro will take this file extract the citations and add refs with the standardized citation Extract words in languages other than latin with \p{InGreek} etc.
* transform to TEI minimal dictionary entries 
* Split as much as possible the information structure
* Pietro will store the Dillmann Dictionary data in GitHub along with the BM data
* A webhook will be set up to link GitHub Dillmann to a web app, hosted by the exist server of BM.
* Accounts will be created in GIThub for collaborators working on the dictionary.
* The app will display the data entry by entry, will provide simple text search functionality and link back to the * Editor to perform basic CRUD operations.
* The app will provide a transformation to make of each standardized citation (1 Cor. ) a link to the text in BM in the DTS format  to do this a student will align in a document the standardized citations and the BM ids available. As new alignment are possible (works record created in BM) the links will become more.
Cristina will prepare 10.000 new ids to be used by the editor to assign to new entries. The app on a create action will pick one, use it and delete it from the list.
* Bibliographical references from the dictionary will be entered as pointers to Zotero
* The app will visualize translations in italics if they are in latin
* The app will provide a browse by citation interface
* The app needs an attribution page, copyright statement before going live.
* The app will expose data via a REST API from eXist.
* Editing of the english version will be done on these same files, using a subset to be defined by the users of the following guidelines http://www.tei-c.org/release/doc/tei-p5-doc/de/html/DI.html
* This might simply include use of
    
    <Entry>
    <Form>
    <Sense>
    <Cit>
    <ref>
    <lbl>    

* Editors of the dictionary will define their guidelines and follow up issues in the Dillmann Github repository.
