# Global Substance Registration System (GSRS) User Guide v2.0

## Disclaimer
The mention of commercial products, their sources, or their use in connection with material reported herein is not to be construed as either an actual or implied endorsement of such products by the Department of Health and Human Services. This presentation reflects the views of the author and should not be construed to represent the views or policies of the Food and Drug Administration.

## Document version history
|Version| Description of change| Author  | Effective date   |
|-------|----------------------|---------|------------------|
|1.0    | GSRS v3.0            | FDA GSRS| November 19, 2021|
|-------|----------------------|---------|------------------|
|2.0    | GSRS v3.1.1          | FDA GSRS| October 28, 2024 |
|-------|----------------------|---------|------------------|
|2.1    | GSRS v3.1.2          | FDA GSRS| August 12, 2025  |
|-------|----------------------|---------|------------------|
|2.2    | GSRS v3.1.3          | FDA GSRS| December 18, 2025|
|-------|----------------------|---------|------------------|
***

## Introduction
GSRS is a database of substances, which are real things that can be definitively described. The definition of the substance makes it unique. GSRS uses various models to capture the definitions. Scientific experts may argue that some of the models listed below are part of another model rather than one of their own. To avoid ambiguity, set forth here on, substances are categorized by GSRS according to ISO 11238 and in such a way that is conducive to database systems. Listed herein are substances that would fall into each model.
There are many ways to access GSRS.

* Search by UNII, name, or unique identifier, see [FDA GSRS UNII Search Service](https://precision.fda.gov/uniisearch)
* Search by UNII, chemical structure, sequence (protein or nucleic acid), name, or unique identifier, see [Public NIH GSRS Database](https://gsrs.ncats.nih.gov/ginas/app/ui/home)
* Developers and informaticians, see [https://gsrs.ncats.nih.gov/#/](https://gsrs.ncats.nih.gov/)

To this end, this guide explains how to browse, search, and register a new substance (chemical, protein, nucleic acid, polymer, structurally diverse, mixture and concept) in GSRS. Carefully read the guide to ensure the correct form is selected when registering substances. Note that features will vary depending on your instance of GSRS. Some instances have forms for registering products, applications, and impurities, which are not covered here.

Registration forms for the following substance classes are available:
•	Chemical
•	Protein
•	Nucleic acid
•	Polymer

***

## Homepage
The homepage contains a blue menu bar on the top that is accessible from all webpages, a Quick Links panel on the left, a query field to search substances, count of each substance type, and links to resources. The top blue menu bar known as the Navigation Pane and the Quick Links panel are accessible from all pages of GSRS. 

### Navigation Pane
The blue Navigation Pane located at the top includes the following:
* **Home button.** Navigates back to https://gsrs.ncats.nih.gov/ginas/app/ui/home 
* **Menu button.** Expands to display options to register, browse, and search for substances.
* **Browse Substances button.** Browse all GSRS records
* **Register**
    * Chemical – small molecules
    * Protein – macromolecule containing one or more amino acid chains
    * Polymer – chemical polymers of known physical-chemicals properties and characterized composition
    * Nucleic Acid – macromolecules containing nucleotides chains
    * Structurally Diverse – whole or part/fraction of an organism (animal, plant, or microbe)
    * Mixture – substances isolated or synthesized together

* **Search drop-down menu expands to display options:**
    * Advanced Search - Search all data fields and structures
    * Bulk Search - Enter more than one query by UNIIs, names, identifiers, and/or InChI Key
    * Structure Search - Search by chemical structure; global similarity, substructure, flex, flex plus or exact search
    * Sequence Search - Search by amino acid or nucleic acid sequence; global and partial sequence search

* **Search Substances.** Text field for querying by UNII, name, identifiers, code, or InChI Key
* **Login.** Login based on your GSRS instance. It may be hidden if your Agency is using single sign-on.

### Quick Links
The Quick Links panel located on the left includes hyperlinks to browse, search and register different types of substances. Note: The Quick Links panel may be hidden when web browsers are not maximized. Click on the right arrow icon to expand the panel. 

### Resources
The following resources are available on the homepage:
* **GSRSFind Excel tools** - GSRSFind is an add-in for Microsoft Excel that gives a user access to data in GSRS for both search/browse and creation/modification purposes. (Note: Write access requires valid credentials!) GSRSFind can augment an existing spreadsheet with data from GSRS. For example, the tool can extract data from GSRS to add chemical structures to a list of UNIIs and much more.
* **GSRS User Guide** - The GSRS Data Dictionary is a comprehensive spreadsheet of all properties of the substance object used by GSRS. You will find descriptions, relative paths, data types, and more for every property present in the GSRS substance model.
*** GSRS Data Dictionary** – a comprehensive spreadsheet of all properties of the substance object used by GSRS. You will find descriptions, relative paths, data types, and more for every property present in GSRS substance models.

## Login and Registrars Page
**Only users with elevated permissions will have access to the registrars page and can access registration forms.** Start by clicking the Login menu located in the upper right-hand corner of the website. Log in with your username and password. Users with single sign-on authentication method will log in automatically. Options to browse, search, and register substances, applications, and products are available here as well as on the Quick Links and Navigation Pane. 

## Browse Substances
The Browse Substances feature lists all substance records in GSRS. The webpage three main features to help you find and filter records:
* Facets View (left-hand pane)
* Header and footer with viewing options (top and bottom)
* Substance records

![image](https://github.com/ncats/gsrs3-main-deployment/blob/75591c345e0c8f07a579264085ead99e10739245/docs/images/user_guide_Folder/image013.png)

### Filters
#### Facet View
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image015.png)

The Facets View allows you to view filters related to specific types of records, such as substance codes and organisms. This feature is only available to users who log in. It is in the upper left-hand corner under the GSRS logo.  The initial view is set to Default. You can change the view by clicking the down arrow to open the drop-down menu.  

#### Facets pane
Facets are available to help refine the search. Expand facet groups by clicking the down arrow/caret highlighted above.  The number of substance records that match the filter criteria are shown to the right. To the left of each filter category name is a green checkbox; check the box of the criteria you want and click Apply. The browser will refresh and reveal those records. 

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image017.png)

#### Any Match and All Match feature
By default, the filters are applied as “Any Match” and will return all records that match any one of the selected options. When selecting more than one facet within a group, the option “All Match” will appear. The All Match indicates you only want records that match all of the selected criteria.
 
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image019.png)

#### Search for facets by name
Each group has a text field to allow you to type and search for facets by name. This feature is useful when a group contains numerous names that are not explicitly displayed.  Click on “More…,” located at the bottom of the displayed list.  Ten more facets will appear.  Similarly, “Show Less” will hide 10 facets.

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image021.jpg)

### Header with filter and viewing options 
* A header is located on all pages that list more than one substance. The header includes advanced viewing and search features. 
* ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image023.jpg) Facet applied to query 
* ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image025.png) Click on the trash can icon to remove a filter 
* ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/editBlue.png) Go to Advanced Search by clicking on the pencil icon
* ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image025.png) Reset button removes applied filters
* Record viewing options: 
    * ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image031.png) List
    * ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image033.png) Full
    * ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image035.png)  Tile
        * ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image037.png)

* Sort by:
    * Relevance
    * Display Name, A-Z
    * Display Name, Z-A
    * Least References
    * Most References
    * Oldest Change
    * Newest Change
    * Highest Molecular Weight
    * Lower Molecular Weight
* Total number of records returned from your query written as a – b of n, where:
    * a is the starting item number of the page
    * b is the ending item number of the page
    * n is the total number of records returned.
    * This feature is also located at the bottom of the webpage.

 ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image039.png)

* Paginators. Navigate by:
    * Items per page. Options available range from 5 to 100 items per page 
    * Sequentially using arrowhead icons: 
       *   ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image042.jpg) Jump to first page
       *   ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image043.jpg) move back one page
       *   ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image044.jpg) move forward one page
       *   ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image045.jpg) Skip to last page  
    * Typing the page number. This feature is also located at the bottom of the webpage.

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image047.jpg)

* “Search Within Results” text field. You may search within the results by entering a name or part of a name. Wildcards (e.g., *) and many other query symbols are allowed. 

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image048.png)

## Substance actions
Quick commands are available below the image of chemicals structure and the substance logos.
### ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image001.png) Download 
* Chemicals – Molfile, JSON
* Protein –Fasta, JSON
* Polymer – Molfile, JSON
* Nucleic Acid – Fasta, JSON
* Structurally Diverse, Concept, Mixture, Specified Substance Group 1 - JSON 
### ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image002.png) Search 
* Chemicals – transfer the structure to the Structure Search interface; there is right click option to open in new tab/window.
* Protein – Sequence Search; select subunit Similarity Search
* Polymer - transfer the structure to the Structure Search interface
* Nucleic Acid - Sequence Search; select subunit Similarity Search
* Search not applicable for Structurally Diverse, Concept, Mixture, Group 1 and Group 3 Specified Substance
### Users with elevated privileges can:
  #### ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/editBlack.png) Edit 
Registrars and users with elevated privileges can edit substance definition and details. 
  #### ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image005.png) Copy 
* Copy Substance to New Form for the whole substance record
* Copy Definition to New Form to get the definition to register a new substance

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image052.png)

## Export substance records
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image054.png) Users with an account have the option to Export substance records from queries.

### File formats 
Many file formats are available for export.
* Tab-delimited (.txt)
* Comma-delimited (.csv)
* Excel (.xslx)
* GSRS bulk, gzipped JSON (.gsrs). These files are intended to be imported into another GSRS instance rather than unzipped.
* SPL term validation (.xml). Export feature file extension will be .spl.xml. You can change the file extension to .xml and it will not corrupt the file.
* Legacy SRS dictionary (.dic)
* Chemical Structure, SD File (.sdf)
* Codes only, tab-delimited (.txt). File extension of export will be .codes.txt. You can change the file extension to .txt and it will not corrupt the file.
* Names only, tab delimited (.txt). File extension of export will be .names.txt. You can change the file extension to .txt and it will not corrupt the file.
* Relationships, tab-delimited (rel.txt). File extension of export will be .relationships.txt. You can change the file extension to .txt and it will not corrupt the file.

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image056.png)

* ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image058.png) Add to List  icon allows you to save search results. Available to logged in users.

### Export instructions
1. ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image054.png) Click on Export icon

2.	Select desired file type of the download
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image060.jpg)

3. ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image062.png) **The Export Preset Options by default is set to PUBLIC_DATA_ONLY. For private records select the “Include Private Data” box.**
To change export parameters:
    * Click on drop-down arrow to view and change options
    * ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image064.png) Click Remove Preset icon to remove options selected
    * ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image066.png) Click on Edit Preset Options for advanced export options.  

Options are divided into three categories. This guide will not provide extensive details for each. Carefully read all the factors if you choose to change them. Otherwise, use the default settings. Remember that the data that you export can be curated in a separate editor. 
* **Expander**. Factors that control the behavior of a Java class that appends related objects when examining a data object before the object is shared
* **Scrubber**. Factors that control the behavior of a Java class that removes non-public parts of a data object before the object is shared
* **Exporter Settings**. Options listed are based on file type selected. Some file types do not options.

4.	Buttons for saving and discarding changes to parameters:
    *  ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image068.png) Cancel or click out of window to exit
    *  ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image070.png) Hide Preset Options to hide options
    *  ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image072.png) Discard Unsaved Changes
    *  ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image074.png) Save New Config
    *   ![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image076.png) Save Changes
5.	Set file name in “Please enter a file name:” text box or use default name.
6.	![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image078.png) Click Export icon to export. Large downloads need time to compile the records. You can continue using GSRS while waiting.
7.	![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image080.png) To check on status of the export, go to the user icon in the upper right-hand corner of the webpage
8.	Click on User Downloads
9.	Status will say “Export complete” when it is ready 
10.	Click on Download icon

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image084.jpg)

***

## Search
GSRS supports several means for searching substances based on user-specified criteria. Users can search by text using a UNII, name, other unique identifiers. Molecular searches using a substructure of a chemical, part of a protein or nucleic acid sequence, similarity (i.e., global), exact, and flex queries are also possible. Furthermore, our advanced search feature allows you to search using a combination of text, structure, and/or attributes.
### Search by text
Users may search for substance by text using the text field for queries located in the blue Navigation Pane located at the top  of every page. This text field for allows you to query by UNII, name, codes, InChI Key, and many other types of unique identifiers.

### Chemicals
GSRS is a chemically aware system and can make use of chemical structure formats for searching and registration. 
#### Instructions
1.	Go to the blue navigation pane located at the top of every GSRS page
2.	Click on the Menu icon
3.	Scroll down to Search
4.	Scroll over and down to Structure Search. This will take you to the Structure Search window. https://gsrs.ncats.nih.gov/ginas/app/beta/structure-search 
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image088.jpg)

5.	Use the chemical drawing tools to draw or import a chemical structure in the structure search window.
There are many ways to import, draw or obtain a machine-readable structure.  The four main ways to import structures are:   
a)	[Draw Structure](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#draw-structure) 
b)	[Get Structure from Name](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#get-structure-from-name)
c)	[Load Image](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#load-image)
d)	[Import Structure from Molfile or SMILES](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#import-structure) 
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image091.png)

6.	[Select search type](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#search-type): [Substructure](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#substructure), [similarity](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#similarity), [exact](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#exact), [flex](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#flex), [flex _plus_](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#flex-plus)
7.	 Click Search icon
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image092.png)
### Draw Structure 
1.	Draw a chemical structure directly into the structure editor using the tools. 
2.	Select search type
3.	Click Search icon

### Get Structure from Name
1.	Below the structure edit, enter the substance name in the search field
2.	Select magnify glass 
3.	Select one of the matching substances (this example selects the one in the red box below). 
4.	Select Apply Structure to transfer structure to editor 
5.	Verify the chemical structure and edit if needed
6.	Select search type
7.	Click Search icon

### Load Image 
GSRS can convert images to structures when it is pasted onto the canvas 
1.	Copy (ctrl+c) high resolution (i.e., clear) image of chemical structure or use a snipping/screenshot tool to load the structure image into your clipboard 
2.	Click on canvas (canvas border will turn blue), 
3.	Paste image by holding (ctrl+v)
4.	Alternatively, drag and drop a local image file to the structure editor window.
5.	Verify the chemical structure and edit using the tools if needed.  
6.	Select search type
7.	Click Search icon

### Import structure
#### Copy/Paste 
Copy/Paste directly into structure search drawing window.
1.	Copy (ctrl+c) molfile contents or SMILES string from a file or chemical drawing software. 
2.	Click on structure search drawing window. The border will turn blue indicating it is ready to receive data.
3.	Paste (ctrl+v). Structure will appear in the window
4.	Select search type
5.	Click Search icon

#### Import molfile or SMILES file
Acceptable file formats are .mol, .smile, and .smi.
1.	Click on Import icon
2.	Select Browse
3.	Navigate to structure location (where it is saved on your computer) and select the file. 
4.	Click on Import icon
5.	Verify the chemical structure and edit using the tools if needed. 
6.	Select search type
7.	Click Search icon

### Export
The option to export is available for chemical structures in the GSRS drawing window. 
1.	Click on Export icon. The export window will open. 
2.	Select the desired format, Molfile (.mol) or SMILES (.smi), by clicking on the tabs.
3.	Export options
    a.	Copy/paste molfile contents or SMILES string from text field
    b.	Click Export icon 
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image098.jpg)

### Search type
#### Substructure 
This type of query is useful for finding a set of chemicals that share a common feature (i.e., substructure, motif, substituent, alert).  Simply input a chemical feature of interest into the structure search window. GSRS will ingest the feature and searches for substances that contain that substructure. This substructure will be highlighted in blue for substances returned in the query. 
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image100.jpg)

##### Query atoms
Complex chemical structure searches that contain attach points, query atoms, and more are supported by GSRS. To access these facets:
1.	Hover over an atom of interest. It will turn lime green.
2.	Right-click the atom
3.	Scroll down to Attach Point, Query Atoms, and Query. 
4.	Move the mouse over to the right arrowhead to view options. 
5.	Select query criteria or type in features when prompted
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image102.png)

#### Similarity
The chemical structure similarity feature performs global similarity searches. The similarity is calculated using chemical fingerprints and applying the Tanimoto-Jaccard similarity equation. Therefore, a similarity cutoff value is displayed and adjustable. For example, a Tanimoto-Jaccard coefficient of 0.5 means that the chemical fingerprints of the query chemical and a different chemical have in common 50% of their fingerprints. Similarly, 0 means no fingerprints in common and 1 means both chemicals have all the same features. Keep in mind that 1 does not necessarily mean identical substances since the fingerprints may not capture every single feature. A similarity cutoff of 0.8 is recommended for the best results (i.e., similarity must be greater than 0.8). The lowest coefficient by default is 0.4. Slide the scale left and right to adjust and click search.
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image103.jpg)

#### Exact
The exact search feature, as the name implies, searches for an exact chemical. The tautomer will also be returned, if any. This type of search is useful for looking up an identical structure. Note that an exact match on structure does not necessarily mean that the definitions are equivalent, as there are other defining attributes besides the chemical structure.
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image105.jpg)

#### Flex
The flex search feature enables you to find chemicals of different stereochemistry or configurations, isotope number, salts/solvates, hydrates, tautomers, and mixtures. Note if a salt/solvate or hydrate is explicitly included in the search, then neutral and anhydrous chemicals will not show in the results.
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image107.jpg)

#### Flex _Plus_
The flex plus feature performs a search of only a moiety and ignores stereochemistry. 

For example, a Flex _Plus_ structure search of atorvastatin calcium trihydrate [UNII 48A5M73Z4Q](https://gsrs.ncats.nih.gov/ginas/app/ui/substances/9b797e83-6e3b-4a2d-9705-1ec284a6b829) would ignore the stereochemistry, calcium salt, and water molecules. The results should include atorvastatin of various stereochemistry, salts, and hydrates. This eliminates the need to remove ions, water, and/or salts in the query.

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/Exact%20and%20Flex%20and%20plus%20searches.png)



***

### Sequence (protein or nucleic acid)
GSRS supports sequence searches to find proteins and nucleic acids. The query sequence is compared to existing records of DNA, RNA or amino acid sequences using a Basic Local Alignment Search Tool (BLAST)-like alignment search.

#### Instructions
1.	Go to the blue navigation pane located at the top of every GSRS page
2.	Click on the Menu icon
3.	Scroll down to Search
4.	Scroll over and down to Sequence Search. Sequence search page will open.
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image110.jpg)

5.	Copy the sequence of the protein or nucleic acid you want to find. Note: For proteins, ONLY USE ONE-LETTER CODES. (e.g.,  The one-letter code of Alanine-Cysteine-Aspartic acid is  A-C-D.)
6.	Paste the sequence into the text box
7.	![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image112.png) **Click on clean sequence button.** This will remove spaces, dashes, numbers, and delimiters from the text box. (e.g., A-C-D will convert to ACD in the window.)
8.	There are three parameters that need to be set:

    a.	[Search identity cutoff](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#search-identity).  The default Search Identity cutoff is 0.9. 
The recommended cutoff is 0.98.

    b.	[Cutoff type](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#cutoff-type): Contains [Alignment Match](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#contains-alignment-match) or [Global Alignment Match](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#global-alignment-match)

    c.	[Sequence type](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#sequence-type): Protein or Nucleic Acid

9.	Click Search

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image116.jpg)

#### Search Identity
The search identify parameter is the similarity cutoff value between the query sequence and records in GSRS. The value is adjustable. The default cutoff value is 0.9. **The recommended cutoff is 0.98.**
#### Cutoff Type
##### Contains Alignment Match  
Contains Alignment Match searches for specific sequences (proteins, RNA, DNA) within chains. This kind of search is useful when searching for a relatively short sequence motif which may be found in a much larger sequence with a few small edits. The score for this alignment is based on how closely the full query aligns with a portion of the target sequence. Searching for a small sequence may return much larger sequences. Searching for a large sequence will not return much smaller sequences. The alignment score is based on the global alignment score for the isolated section of the target rather than the whole chain.

##### Global Alignment Match
This sequence alignment search type searches for substance sequences (proteins, RNA, DNA) which are similar to the complete query. This kind of search is useful when searching for a complete sequence (e.g. a protein subunit, peptide, oligonucleotide, etc.) where the goal is to find a substance with a nearly exact complete sequence match. This can be useful in finding potential transcribing errors and typos on existing protein and nucleic acid substances as well as helping to find analogs to a given substance. As with all sequence search types, the search is done across all subunits within a given sequence-containing substance (proteins and nucleic acids). Alignment scores are based on the Levenshtein edit distance between the query and target, divided by the length of the larger sequence.

#### Sequence Type
Sequence type indicates whether you want to search for a protein or nucleic acid. Select protein for an amino acid sequence in the text field. Likewise, nucleic acid for a nucleotide sequence.

### Interpreting results
Matching records will be displayed with additional details about how the records matched the query sequence. The similarity metrics are:
* Identity
* Local
* Sub
* Matched – number of amino acids or nucleotides that are the same
* Target sites – position of amino acids or nucleotides that align. 
* Sequence alignment - amino acids or nucleotides are aligned to show overlap
![image](https://github.com/user-attachments/assets/fa374e1f-74ef-4907-8322-b3a9bcc29ea4)

## Advanced search
Advanced search allows you to search all data fields and substances
There are few ways to access Advanced Search:
* Click on the Menu bar next to the Global Search bar, select Advanced Search
* From the top Navigation bar, scroll down to Search, then select Advanced Search
* Quick Links menu left pane, select Advanced Search 

![image](https://github.com/user-attachments/assets/1e92d78f-5765-4aeb-9c5b-c2842226cb79)

## Bulk Search
Bulk Search - Enter more than one query by UNIIs, names, identifiers, and/or InChI Key
There are few ways to access Bulk Search:
* From the top Navigation bar, scroll down to Search, then select Bulk Search
* The permanent URL is: https://gsrs.ncats.nih.gov/ginas/app/ui/bulk-search.

![image](https://github.com/user-attachments/assets/a1bed5a2-6486-457d-8359-c6af3f249de6)

## Using existing GSRS records to search for another substance
### Structure search from existing chemical
You can quickly transfer a chemical structure found in GSRS to the structure search window.  
1.	Go to the chemical of interest
2.	Click on the magnify glass located underneath the image of the chemical structure
3.	Click on the “Search Structure” pop-up message. The chemical structure will import in the structure search window
4.	Modify the structure using the drawing tools, if needed
5.	Select the search type
6.	Click Search icon
### Sequence search from an existing protein or nucleic acid
1.	Transfer a structure found during a text search or browse session using the results pane search icon.  
2.	From an existing GSRS substance record, you can transfer a sequence found during a search or browse session from the browse results pane to the Sequence Search screen.  
3.	From your substance, select the magnify glass  
4.	Select the subunit (if more than one)
5.	The sequence search screen will be displayed and populated with the selected subunit and default matching criteria.

***
 
# Registering substance information
## Substance registration requirements

The minimal requirements* to complete a registration form are:
1.	One Definitional Reference. See Appendix II. Examples of Definitional References.
2.	One Name. Appendix III. Examples of Names and Type.
3.	Unique molecular composition or taxonomy

**REMINDER: [Search ](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#search) for the substance in GSRS before registering to avoid entering duplicates.**

***While the above are the minimal requirements to submit a substance, more information is needed to verify the identity. Registrars will double-check the data inputted. Unique substance definitions that can be cross-referenced to reliable sources will receive a UNII.**

### Definitional references instructions
Before registering, determine if there is enough information to deem the substance unique. 

1.	Go to the Overview section located at the top of every registration form.
2.	Go to the Definition Type field. Click on the drop-down arrow. Two options are available. Select one of the two:
    - a.	Select Primary. Go to step 3.
    - b.	Select Alternative. 
        -  i.	Definition Level will change to Primary Substance field.
        -  ii.	Click in the Primary Substance text field. Simply start typing the name of the substance. A menu will autosuggest names. Select the name. Click on the magnifying glass icon. Go to step 4.
3.	Go to the Definition Level field. The default level is Complete.
4.	Confirm or change the Record Level Access. 
    - a.	Proprietary/Confidential. Access is set to PROTECTED by default. The padlock icon is locked.
    - b.	Public. For publicly available substance definitions, click on the padlock Record Level Access icon, and uncheck the PROTECTED box. The padlock icon will become unlocked icon. 
5.	Go to Definitional References region located at the bottom of the Overview section. The region will turn light grey as you hover over it. Click on it to expand the region. This will reveal references if any have been added.
6.	Click on Create new (+) to add a reference. The required fields are Source Type and Source Text/Citation. See [Appendix I. Examples of Definitional References](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#appendix-i-examples-of-definitional-references) for examples. 
Note: If you have entered at least one reference in the form prior to filling out this section, you will have the option to reuse a reference.
7.	Click on Source Type drop-down arrow. Scroll is on the right. Scroll up and down to view all sources. 
8.	Click on Source Text/Citation text field. Enter the citation.
9.	Confirm or change the Access. The default access does not have any restrictions. The padlock icon is be unlocked. 
    - a.	To protect the reference, click on the Access unlocked padlock icon. Check the PROTECTED box. The padlock icon will become locked icon. 
    - b.	For publicly available substance definitions, check the Public Domain box. Make sure the Access padlock icon in unlocked. Go to the Tags field. The sources tags menu will appear. Scroll to down and select PUBLIC DOMAIN RELEASE or simply start typing and the filed will autogenerate the tag. click on the padlock Record Level Access icon, and uncheck the PROTECTED box. The padlock icon will become unlocked icon. 
10.	Click Save.

### Definition type
#### Primary
Primary indicates that the data in the form describes the molecular composition or taxonomy of the substance.
#### Alternative
Alternative is used to indicate there another model can be used to describe the substance; however, it is less preferred from a databasing perspective. This type can only be used with a Primary substance. Once Alternative is selected a Primary substance field will appear. 
#### Primary Substance
Primary Substances records contain information that best describes the substance. Alternative definitions and other relationships can be mapped to the primary substance.

#### Example
In plain terms, the primary substance is what you think it is. See [melanotan II](https://gsrs.ncats.nih.gov/ginas/app/beta/substances/ea753edd-ab89-4212-8f75-d704ff9b05e3) and its [alternative definition](https://gsrs.ncats.nih.gov/ginas/app/beta/substances/cc9617ce-31f8-491f-b5ad-f16f4a10f042) for example. The primary substance is a chemical. The alternative definition is a protein. This allows us to capture the chemical structure, amino acid sequence, and modified amino acids together under one record.

![image](https://github.com/user-attachments/assets/2318735c-c6aa-4adf-848c-2dbdb8d32e16)

### Definition level
#### Complete
Complete indicates the information entered in the registration form provides enough precise detail to distinguish the substance as unique. The molecular composition, a physical-chemical property, or a description that defines the substance is provided. 
#### Incomplete
Incomplete indicates more information is needed. This may be used when you encounter a substance and are in the process of verifying the identity.
#### Invalid
Substances with data stored as file types other than JSON or non-standard JSON formats that were imported into GSRS have been deemed INVALID DEFINITIONS. Typically, the scenario applies to legacy datasets. The current GSRS interface may not be able to properly read the data. Registrars need to manually edit the JSON object contents in the registration form. 
#### Representative
Representative indicates the definition represents a generalized assumption about the substance. These substances may exist in an amorphous state or their molecular composition slightly varies from sample to sample (naturally occurring inorganic polymers, modified natural products). Substances maybe registered using the Concept form and upgraded to a different class as more information is received (e.g., cosmetic ingredients with vague definitions)
### Other references
All names, codes, relationships, properties, etc. should be cited. The References section automatically appends each created reference. Add, update, or remove references when appropriate. You may reuse any reference, including the definitional reference, when citing information. Avoid “Creating new (+)” references when they can be reused. Be sure to check the Public Domain checkbox for all public references. Lock confidential or proprietary references by clicking on the Access padlock icon and check PROTECTED. See [Appendix I. Examples of Definitional References](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#appendix-i-examples-of-definitional-references) for examples.

## Names
The Names section accommodates multiple names, synonyms, and codes.  **A minimum of one name is required for every record.** By default, the first name entered is the Display Name (DN). The Display Name should be one that best describes the substance or the commonly used name. You may change it by clicking the DN button next to Name text field. 

**Note:** _GSRS used to standardize all names uppercase and the brackets, if any, to parentheses. Names in this format can still be found in GSRS. **However, please follow the naming rules described herein going forward.**_

### Entering Names

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image126.png)

1.	Scroll down to the Names section.
2.	Click on the Add Names (+) button.
3.	Enter the name (required) in the text field and format names according to [Type](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#types-of-names).
Note: GSRS used to standardize all names uppercase and the brackets, if any, to parentheses. Names in this format can still be found in GSRS. However, please follow the naming rules described herein going forward. 
4.	Click on the drop-down arrow and select a Type (required).
Common Name is the default for any new name. The Type must be changed if the name being entered into GSRS is a Code, Systematic Same, etc.
5.	Add a reference. Then, click Save.
    * a.	Click on the Create new (+) button or 
    * b.	Click the Reuse (+) button. Reuse Substance References window appears with a list of previously used references. Select using the Apply checkbox(es) on the left.
6.	Confirm or change access. 
    * a.	Access to the name is public by default.
    * b.	For proprietary names or to keep the name confidential, click on the padlock Access icon, and click on the PROTECTED checkbox. The padlock icon will become a locked icon. 
7.	Click on the Add Names (+) button to add more names. Repeat steps 3-7.

**Tip:** All names require a reference (i.e., where the name was found). There is a **Apply to** button to the right of the reference that allows you to apply a reference to all names at one time or all names without references.

![image](https://github.com/user-attachments/assets/48e9803d-268d-4314-9dd4-461cd6093386)

### Additional fields
#### Languages
The Languages field indicates the origin of the name. English is the default language. 
**Change Language**
1.	![image](https://github.com/user-attachments/assets/d8f2a55f-b5d2-443b-843a-439908119a11) Click the (x) icon to remove English.
2.	Click inside the Languages field to view the Language menu.
3.	Scroll is on the right. Scroll up and down to view all Languages. You may also type the first letters of a language to see it is available. 
4.	Select a language.

#### Domains
The Domains field denotes the type of product (e.g., biologic, drug, cosmetic, etc). This is done when adding an [Official Name](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide/_edit#_Official_name) to the document.  Other types of names, such as a code or systematic name, do not need a Domain tag. Update when known. You may leave blank if you are unsure.

**Change Domains**
1.	Click inside the Domains field to view available options.
2.	Scroll is on the right. Scroll up and down to view all domains.
3.	Select a domain 

#### Jurisdiction
The jurisdiction indicates the language of origin or the country, region, territory, etc. where the substance was named and is commonly used. The United States may be used as the jurisdiction when the name is used globally.
1.	Click inside the Jurisdiction field to view available options.
2.	Scroll is on the right. Scroll up and down to view all jurisdictions.
3.	Select a Jurisdiction.

### Types of Names
**Examples of types of names and format**
![image](https://github.com/ncats/gsrs3-main-deployment/tree/main/docs/images/user_guide_Folder/typesNamesFormat.png)
#### Official name
An official name is designated by an organization or governing body such as INN, USAN, JP, etc. The format is proper case (i.e., First Letter of All Words Capitalized). The [language](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#languages), [domain](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#domains)and [jurisdiction](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#jurisdiction) should be added too, especially when the name is not in English (e.g., The drug name is 艾瑞利, the language is Chinese, the jurisdiction is China). It is inferred that the language is English and the jurisdiction is the United States if these fields are left blank. The United States may also be used as the jurisdiction when the name is used globally. 
**Instructions**
1.	Scroll down to the Names section.
2.	Click on the Add Names (+) button.
3.	Enter the official name of the substance in the text field. The format is proper case (i.e., First Letter of All Words Capitalized). 
4.	Go to Type and click on the drop-down arrow. Select Official Name. 
This will review the Naming Organizations field that was hidden. 
5.	![image](https://github.com/user-attachments/assets/6264c05d-f9f7-4fde-b98f-0c9ea4cb14e8) The Access padlock icon should be unlocked by default and indicates the name is public. Select PROTECTED, when necessary. 
6.	Add a reference. Then, click Save.
    * a.	Click on the Create new (+) button or 
    * b.	Click the Reuse (+) button. Reuse Substance References window appears with a list of previously used references. Select using the Apply checkbox(es) on the left.
7.	![image](https://github.com/user-attachments/assets/d6f7524d-02ca-4082-a3a1-d26ec1b8fb45) Click on the Naming Organizations heading or within that region as shown in the figure below. This will expand the field.
8.	![image](https://github.com/user-attachments/assets/b658d110-e9d8-4dab-9f7e-f3dbdfaf7056) Click on the (+) icon to add a naming organization.
9.	Under the Naming Organization field, click on the drop-down arrow. Scroll is on the right. Scroll up and down to view organizations. 
10.	Select the organization.

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image138.jpg)

#### Brand/Trade name
Brand Name is a name marketed under a proprietary, trademark-protected name (e.g., Brand names such as TYLENOL®, Mucinex®, LIPITOR®, Advil® should be registered as TYLENOL, MUCINEX, LIPITOR, and ADVIL, respectively.) The uppercase format makes the name discernable and promotes efficient queries.
#### Code (i.e., code names)
Code names are assigned to substances and products for registration purposes or to mask the identity of a proprietary subject. Typically, codes should be standardized to uppercase letters, a hyphen in between, then numbers (e.g., LETTERS-123).
##### _Chemical Abstracts Service (CAS) and SciFinder®_
Chemical Abstracts Service (CAS) is a division of the American Chemical Society that deals with chemical information. 

A CAS Registry Number® (CAS RN®, CAS Numbers) is a unique code that they assign to chemicals and classes of chemicals. While CAS numbers are codes, they should be listed in the separate [Codes](fill in URL later) section of the registration form.

Codes found in CAS SciFinder® under the their Other Names and Identifiers section will be listed in uppercase letters, space in between, then numbers (e.g., LETTERS 123). The dash typically found in codes names are removed in SciFinder®. **When capturing these code names in GSRS, standardize to uppercase letters, replace the space with a hyphen, followed by numbers (e.g., covert LETTERS 123 to LETTERS-123; CI 981 to CI-981).**

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image140.jpg)

##### NSC Number
NSC Numbers were originally known as Cancer Chemotherapy National Service Center numbers. These number are now managed by the NCI Developmental Therapeutics Program (DTP). To preserve the numbers and improve interoperability, NSC numbers are listed in the Names and Code sections of the registration form. 

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image142.png)

#### Common name
Common names are names used globally to refer to a substance. It is usually short, unique, and easy to recognize. Common names also include generic names assigned by INN, INCI, and/or USAN. Except for ones assigned by INN, common names should be formatted using sentence case, where the first letter of the name is capitalized and all other letters are lower case (e.g., Isopropyl alcohol). INN use all lowercase letters. Furthermore, names given by an organization need source tags (e.g., iloprost [INN]). See [source tag](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#source-tag) section.
#### Systematic name
The systematic name of a chemical is derived directly from the molecular structure using rules, such as an International Union of Pure and Applied Chemistry (IUPAC) name. Likewise, the chemical structure can be created from the name. The systematic name should be formatted using sentence case (e.g., 2-Propanol).
### Source tag
Source tags are added to names to enable rapid data retrieval. They are also used for naming conventions that use special cases and/or indicate the name was given by an organization (e.g., iloprost [INN]). Use square brackets and upper case (i.e., Name [SOURCE TAG]) when referencing with source tags (e.g., [USP], [EP], [WHO-DD], [INCI], [EP IMPURITY]). This enables the standardizer to identify the source tags at the end of names, which are used for indexing. Must be at the end and a space before the open bracket.
**Example of naming organizations, format, source tag, and example**
![image](https://github.com/user-attachments/assets/981e30d2-2ffb-4516-971b-839c4e2a8a0c)



***
## Codes (i.e., identification (ID) numbers)
Codes are identification (ID) numbers assigned to substances typically for cataloguing, databasing or registration purposes. Unlike [code names](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#code-ie-code-names) that are used to mask the identity of a substance during research and development or assigned when a name has not been chosen yet, codes described here are typically autogenerated by an organization and are unique.
The Codes section accommodates multiple codes. By default, the section is collapsed, but it can be expanded to add and view more codes. There are four main parts of a code are Code System, Type, code, and reference.

**Entering codes**
1.	Scroll down the form to the Codes section.
2.	Click on Add Codes (+) button.
3.	Enter the Code System. Click on the drop-down arrow and scroll up or down to view all.
4.	Enter the Type. Click on the drop-down arrow and scroll up or down to view all.
5.	Enter the Code. Click on the drop-down arrow and scroll up or down to view all.
6.	Add a reference. Then, click Save.
    * a.	Click on the Create new (+) button or 
    * b.	Click the Reuse (+) button. Reuse Substance References window appears with a list of previously used references.
7.	Confirm or change access. 
    * a.	Access to the name is public by default.
    * b.	For proprietary names or to keep the name confidential, click on the padlock Access icon, and click on the PROTECTED checkbox. The padlock icon will become a locked icon. 
8.	Click on the Add codes (+) button to add more codes. Repeat steps 2-7.
9.	Click on the Validate and Submit button located at the top of the form. Resolve error and warning messages, if any.
10.	Click on the Submit button.

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image144.jpg)

### Optional fields
Instructions Pending

### Code System 
The Code System is often an organization, the acronym of an organization, or the name of a database.
### Type
The Type provides additional information about the definition of the substance
#### Primary
The primary code is an ID number that is linked to the accurate definition of the substance.
#### Alternative 
Alternative indicates that the code is synonymous with the Primary code. It is often used for code that is commonly used but the molecular description attached to the code is not accurate.
#### Superseded 
Superseded indicates the code was once used to identify the substance and is no longer used. However, for archival purposes, GSRS is capturing the code.
#### Non-specific stereochemistry
Non-specific stereochemistry indicates that there are chiral centers of the chemical are not defined. Do not use this type for a racemic chemical.
#### Non-specific stoichiometry
Non-specific stoichiometry indicates that the number of molecules are not explicitly stated.
#### Concept

#### Generic (Family)
#### Major component structure/sequence
#### No Structure given
#### Non-specific substitution
### Code
The code is the identifier and is unique within the code system.

# Relationships
The section accommodates multiple relationships.  By default, the section is collapsed but can be expanded to view more relationships.  When relationships are added, the inverse relationship is added to the related substance record most of the time.

1.	Scroll down the form to the Relationships section.
2.	Click on Add Relationships (+) button.
3.	Enter the Related Substance. This can be done three ways:
     * a.	Type directly into the text field. GSRS will suggest substances as you write. You may also scroll up or down the list to view suggestions. Click on the correct substance. Then, click on the magnifying glass. 
     * b.	Structure Search. Click on the Structure Search button. Use the chemical drawing tool to draw the structure. Click Search. Review the results. Click on Select Substance. If the substance you are looking for is not available, click on “Seed new registration with structure” which will open a registration form in a new window. Refer to the [Registration](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#registering-substance-information) chapter for instructions.
     * c.	Name Search. Click on the Name Search button. Type the name in the text field. Click on the magnifying glass icon. Review the results. Click on Select Substance.
Note: This feature is beneficial for those who want to see the chemical structure before making a decision.
4.	Enter the [Type](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide/_edit#_Type). Click on the drop-down arrow and scroll up or down to view all.
5.	Confirm or change access. 
     * a.	Access to the name is public by default.
     * b.	For proprietary names or to keep the name confidential, click on the padlock Access icon, and click on the PROTECTED checkbox. The padlock icon will become a locked icon. 
6.	Add a reference. Then, click Save.
     * a.	Click on the Create new (+) button or 
     * b.	Click the Reuse (+) button. Reuse Substance References window appears with a list of previously used references.
7.	Click on the Add Relationships (+) button to add more relationships. Repeat steps 2-6.
8.	Click on the Validate and Submit button located at the top of the form. Resolve error and warning messages, if any.
9.	Click on the Submit button.
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image146.jpg)
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image148.jpg)

## Related substance
While in edit mode, the **Related Substance** is the substance you want to link to the record.
## Type
The **type **indicates the relationship between the record (i.e., the one you are editing) and the Related Substance. 

## Impurity relationships
The term impurity is broad term that collectively describes almost everything found in drug substances and drug products that are not the active ingredient. To simplify instructions, the term impurity will be used. You may use other terms as you see fit in your instance such as starting material, intermediate, reagent, side product, and etc. 

Use the **PARENT <-> IMPURITY relationship** to link drug substance impurities **(i.e., free acid/free base form)** to the active ingredient. **The free acid/free base form is the impurity, which are normally identified as peaks in a chromatogram, where the counterion is not relevant.** Salt, solvate, and hydrate forms should be linked to the free acid/free base (Figure X). 

New impurities are usually registered long after the active ingredient becomes a record. Therefore, it is likely you will have the impurity record open and in edit mode. The instructions below are written based on this assumption.
1.	Go to the impurity record.
2.	Click on the edit record icon (pencil icon).
3.	Scroll down to the Relationships section
4.	Scroll down the form to the Relationships section.
5.	Click on Add Relationships (+) button.

### Use this table to as a guide to properly map the relationship
| If Substance is…     | Then, Type is…            |
|----------------------|---------------------------|
| Active ingredient    |Parent       --> Impurity  |
|----------------------|---------------------------|
| Salt, solvate        |Salt/solvate --> Parent    |
|----------------------|---------------------------|
| Hydrate              |Solvate      --> Anhydrous |

Examples of the relationship between select active ingredient, impurity, and salt/solvate
![[image](https://gsrs.ncats.nih.gov/ginas/app/beta/substances/63f538c5-e639-4ea6-8d99-0fd02f87c99a)](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/impurityRelationshipAI_imp_saltsolvate.png)
![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/impurityRelationshipAI_imp_saltsolvateII.png)

For example, the active ingredient (e.g., [Brivaracetam](https://gsrs.ncats.nih.gov/ginas/app/beta/substances/63f538c5-e639-4ea6-8d99-0fd02f87c99a)) should ONLY map to the moiety (the single molecular structure) of the impurity. The salt/solvate (e.g., [2-Aminobutanamide hydrochloride, (R)-](https://gsrs.ncats.nih.gov/ginas/app/beta/substances/33c37164-39e5-4416-aece-c237c8b9cfea)) should be registered as well and linked to the moiety.
***

# **Substance Registration**
Instruction for entering the molecular/structural/taxonomy details, physical and chemical properties, composition and specifications are places here according to substance type.

**Instructions in progress**

## Chemicals

A chemical is a small molecule or substance that is defined by atoms and bonds. Moreover, the chemical definition should contain as much known information as possible about stereochemistry, configurations, optical activity, and molar ratio. This is to ensure that you are accurately describing the chemical included in your submission.

1.	Determine if the chemical exists in GSRS. Search by [chemical](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#chemicals). Register the chemical if no results return.
2.	Go to the blue navigation pane located at the top of every GSRS page.
3.	  Click on the Menu icon.
4.	Scroll down to Register.
5.	Scroll over to Chemical. The chemical registration window will open.
6.	Enter the [Definition](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#definitional-references-instructions), [Name](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#names), and relevant identifiers (e.g., codes, relationships) using instructions provided in the substance registration requirements section.
7.	Scroll down to Structure section. Click on the drop-down arrow to reveal the default JS Draw tool. The Ketcher drawing tool is also available. Access by clicking on the Toggle Editor to Ketcher hyperlink located above the upper-right corner of the JS Draw window.
8.	Use the chemical drawing tools to draw or import a chemical structure in the structure search window.  If needed, see previous instructions on how to [Draw Structure](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#draw-structure), [Get Structure from Name](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#get-structure-from-name), [Load Image](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#load-image), [Import structure](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#import-structure), [Import molfile or SMILES file](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#import-molfile-or-smiles-file).
9.	The molecular weight, stereochemistry, and optical activity will automatically populate. Verify that the values match that of the source.  Update structure if needed.
10.	 **CHECK FOR DUPLICATES.** Click on the Check for duplicates icon. Review and address potential duplicates and warning messages. A green Success icon ( ) and message stating, “Structure is unique” will appear if there are no issues with the structure.
11.	**VALIDATE FOR SUBMISSION.** Click **Validate for Submission**. Review and address all warning messages and error messages. Warning messages may be dismissed if the entry was intentional. Errors must be addressed.
12.	If there are no issues with your submission, the message will appear at the top stating, “Substance is Valid. Would you like to submit?” 
13.	**SUBMIT.**  Click the **Submit** icon if you are satisfied with your submission. You may also click the cancel button if you need more time.
14.	A confirmation message stating, “Submission Success” and “Substance was submitted successfully” will appear if the system created a record. Three additional options will appear. You may: Continue editing the record, Go to Browse page, or View substance. You can always go back and edit the record at a later time.


## Proteins
Proteins shall be defined by the final expressed sequence; pre-pro-proteins and pro-proteins are excluded.

1. **Check for duplicates.**
     * i. Determine if the protein exists in GSRS by using the [Sequence Search](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#sequence-protein-or-nucleic-acid). 
     * ii. Copy the amino acid sequence from a reliable source and paste it into the text box. Click on the clean sequence button.![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/image202.png)
     * iii. Set the Search Identity value to 0.98, Cutoff Type to Global Alignment Match, and Sequence Type to Protein. Click search
     * iv. Review the results. Continue with registering the protein if it does not exist in GSRS.
2. **Register a new protein.** Go to the blue navigation pane located at the top of every GSRS page. 
3. Click on the Menu icon.
4. Scroll down to Register
5. Scroll over to Protein. The protein registration window will open.
6. Describe the [Definition](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#definitional-references-instructions) and enter the reference, [Name](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#names), and relevant identifiers (e.g., [Codes](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#codes-ie-identification-id-numbers), [Relationships](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#relationships) using instructions provided in the substance registration requirements section.
7. Access level should be set to protected if the sequence information is not public, even if the name and target information are public 
8. **Protein Details.** Scroll down to Protein Details section. Click on the drop-down arrow to view the fields. Review the terms listed in Protein Type, Protein SubType, Sequence Origin, and Sequence Type. Select the best terms.
9. **Subunits.** Go to the Subunits section. Click on the Add Subunits (+) button  . The section will expand and reveal a text box. Copy the one-letter-code amino acid sequence of a subunit from a reliable reference. Paste the sequence into the Subunit 1,2,3,_…n_text box. Click the Clean button. Click the Save button. Repeat for additional subunits.
	* **NOTES**
     * Add one subunit at a time. Register the subunits in the order of longest to shortest sequence (i.e., heavy chains then light chains).
     * Exclude pre-protein sequences. Either methionine (M) or N-formylmethionine (fMet) are the first amino acids incorporated into new proteins, depending on the organism, during translation. However, they are not always the first amino acids in mature protein since they could be removed after translation.
     * For recombinant, bispecific proteins, it is possible for the light chain to be heavier than the heavier chain. In these cases, register the heavy chain and then the light chain as pairs. See [REOZALIMAB](https://gsrs.ncats.nih.gov/ginas/app/ui/substances/f9786d2f-2bf2-4314-94e8-be904e8b408b).
10. **Regions of Interest.** Click on the Add Feature (+) button  . An “Add / Modify Feature” window will pop-up. Add the name of the feature, which will be displayed when users browse or query GSRS. Enter the Site Range or click on the beginning and end of residue sites where the feature is located. Click the Save button. The site will be highlighted. A pop-up message stating, “Feature added under “Properties” will appear. Click OK.
11. **Other Links.** Go to the Other Links section. Click on the Add Other Links (+) button  . The section will expand and reveal the Sequence Type field. Click on the drop down menu icon and select the linkage type that best describes the sequence. Next to the Sequence Type field is the link field to indicate the location of the site.  Click on the pencil icon  . A “Select Sites” window listing the subunit(s) and sequence(s) will pop-up. Enter the Site Range or click on the beginning and end of residue sites where the feature is located. Click the Save button. Repeat for additional links.
12.	**Glycosylation.** Go to the Glycosylation section. Click anywhere in the section to reveal the contents. The Glycosylation Type field is an optional field and based on the controlled vocabulary of your instance. To add C, N, or O glycosylation sites, click on the pencil icon   . A “Select Sites” window listing the subunit(s) and sequence(s) will pop-up. Enter the Site Range or click on the beginning and end of residue sites where the feature is located. Click the Save button.
13. **Disulfide Links.** Go to the Disulfide Links section. Click on the Add Disulfide Links (+) button  . The section will expand.  There are two ways to enter the data shown below. Enter residue pairs one at a time. Click on the Add Disulfide Links (+) button to add additional links.
     * **a.**	Click on the To* and From* fields drop down menu to reveal available cysteine residues. Enter one pair at a time.
     * **b.**	Click on the pencil icon   next to the To* and From* fields. A “Select Sites” window listing the subunit(s) and sequence(s) will pop-up. You may manually type the residue location in the Sites text field or go directly to the sequence and click on the desired residue.  Select one pair at a time. Click the Save button. 
14. **Glycosylation.** Go to the Glycosylation section. Click anywhere in the section to reveal the contents. The Glycosylation Type field is an optional field and based on the controlled vocabulary of your instance. To add C, N, or O glycosylation sites, click on a pencil icon   . A “Select Sites” window listing the subunit(s) and sequence(s) will pop-up. Enter the Site Range or click on the beginning and end of residue sites where the feature is located. Click the Save button.
15.	**Modifications.** Modifications to the protein without sufficient information be captured as Agent modifications. Agent modifications may be updated to structural modifications as more information becomes available.
     * a.	**Agent Modifications.** Click on the  Add Agent Modifications (+)  button to expand the card.
          * i.	_**Agent Substance**_ – Place the cursor in the Agent Substance text field. Type the name of the substance (e.g., amino acid, group, substituent) that was modified. Names should autofill. Select the substance. If the substance is not available, you will need to register it and return to this field.
     * * ii. _**Modification Process**_ – Click on the drop-down menu and select the term that best describes the process.
     * * iii. _**Modification Type**_ – Click on the drop-down menu and select the term that best describes the type.
     * * iv. _**Modification Role**_ – Click on the drop-down menu and select the term that best describes the role.
     * * v. _**Amount**_ – Click on the plus-sign icon ( ). An Add Parameter window will pop-up. Enter the amount parameters and click Save.
     * * vi. _**Group**_ – More than one agent may be used to modify the protein. If the agent or agents were added in steps or groups, enter a number or letter to indicate the agents or group of agents used in a process.
     * * vii. _**Repeat**_ for additional agent modifications.
     * b.	**Structural Modifications.** Click on the  Add Structural Modifications (+) button to expand the card.
          * i.	_**Molecular Fragment**_ – Place the cursor in the Molecular Fragment text field. Type the name of the fragment (e.g., amino acid, group, substituent) that was produced by the post translational modification. For example, (e.g. pidolic acid is the fragment produced by N-terminal pyroglutamate formation). Names should autofill. Select a substance. If the name of the substance is not available, you will need to register it and return to this field.
          * ii.	_**Modification Type**_ – Click on the drop-down menu and select the term that best describes the type.
     * * * 1.	_**Moiety:**_ Use moiety modification for salts or solvates
     * * * 2.	_**Ligand Binding or Metal Binding:**_ Use to describe chelates, metal binding sites
          * iii. _**Sites**_ – Click on the pencil icon   . A “Select Sites” window listing the subunit(s) and sequence(s) will pop-up. You may manually type the residue location in the Sites text field or go directly to the sequence and click on the desired residue.  Select one pair at a time. Click the Save button.
          * iv.	_**Extent**_ – Select partial or complete. _**Note: If the extent is partial, enter the amount of modification.**_
          * v.	_**Amount**_ - Click on the pencil icon  .  An “Edit Parameter” window will pop up. Enter the amount and click Save.
          * vi.	_**Location**_ – Click on the drop-down menu and  select the best term
                    Note: If the modification is RESIDUE-SPECIFIC, the Sites field will disappear.
          * vii. _**Residue Modified**_ - Selected the amino acid that was modified.
          * viii. _**Group**_ – If needed, enter a number or letter to indicate order of modification or group of modifications.
          * ix.	**Repeat for additional modifications**
     * c. **Physical Modifications** use a process to change the state of matter or grade of the protein.
          * i. **Modification Role** - Click on the drop-down menu and select the term that best describes the role of the process.
          * ii. **Parameters** - Click on the plus-sign icon (+). An Add Parameter window will pop-up. Enter the amount parameters and click Save.
          * iii. **Group** – If needed, enter a number or letter to indicate order of modification or group of modifications.
          * iv. Repeat for additional modifications
16. Click Validate for Submission. Review and address all warning messages and error messages. Warning messages may be dismissed if the entry was intentional. Errors must be addressed.
17. If there are no issues with your submission, the message will appear at the top stating, “Substance is Valid. Would you like to submit?” 
18. Click the Submit icon if you are satisfied with your submission. You may also click the cancel button if you need more time.
19. A confirmation message stating, “Submission Success” and “Substance was submitted successfully” will appear if the system created a record. Three additional options will appear. You may: Continue editing the record, Go to Browse page, or View substance. You can always go back and edit the record at a later time.






## Polymer
Polymers shall refer to materials that are polydisperse and contain structural repeat units. This model applies only to organic polymers not made of amino acids or no nucleic acids. Inorganic polymers or polymers held together by ionic bonds, such as minerals are defined elsewhere.  
See Examples: [PHENYL METHICONE (500 CST)](https://gsrs.ncats.nih.gov/ginas/app/ui/substances/02f7ec29-e245-4192-86b0-8eda7ccf1f42) and [POLYQUATERNIUM-67 (400 CPS; 2.0-2.2 N%)](https://gsrs.ncats.nih.gov/ginas/app/ui/substances/f6464372-6161-475d-8a4b-404cb60ed2cd)
1.	**Before you begin: Determine if the polymer is a duplicate before registering.** 
	* a.	First, [search by the name](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#search-by-text) of the main polymeric chain (parent substance) and monomer(s). Also search by synonyms. Make a note of the records, because the name of the monomer is a required field.
	* b.	Then, **search by structure** using parts of the polymer or repeat unit. Go to the [Structure Search](https://gsrs.ncats.nih.gov/ginas/app/beta/structure-search) option, draw or import----parts of polymer or repeat unit, set search type to **Similarity**, and click **search**. Make a note of the records. 
	* c.	Register the main polymeric chain and monomer if no results return. 
2.	Go to the blue navigation pane located at the top of every GSRS page.
3.	  Click on the Menu icon.
4.	Scroll down to Register.
5.	Scroll over to Polymer. The polymer registration window will open.
6.	Enter the [Definition](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#definitional-references-instructions), [Name](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#names), and relevant identifiers (e.g., codes, relationships) using instructions provided in the [substance registration requirements](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#substance-registration-requirements) section.
7.	**Polymer Classification**. Scroll down to Polymer Classification section. Click anywhere in the section to expand it.  If available, document the characteristics of the polymer using the fields (Polymer Class, Polymer Subclass, Source Type, Polymer Geometry). Click on the drop-down arrow to view prepopulated choices.
8.	**Parent Substance**. Type the name of the polymeric parent substance (name of main chain) to reveal available options. If not available and needed, you may register it. Leave blank if not applicable.
9.	**Monomers**. Scroll down to Monomers section. Click on the Add Monomers (+) button. 
	* a.	**Monomer Substance**. Start typing the name of the monomer to reveal available substances. If not listed, you will have to register it. 
	* b.	**Monomer Type**. Click on the drop-down arrow to view prepopulated choices.
	* c.	**Defining** ( ). The “Defining” indicator is used for designating a property as one that is unique to this particular polymer.  
10.	Describe the amount of repeating units present. 
	* a.	Amount. Click on the plus sign next the word amount  . A parameters window will open. Click on the Type drop down menu to view prepopulated choices. The amount type should be Mol Ratio or Weight Ratio. Enter the amount and units. Click Save.
		* * i.	The amount parameters could be the average amount, low/high range, or low/high limit. 
		* * ii.	**Units**. The units should be per polymer for homopolymers and no units for copolymers. Note that ratios do not have units. 
For example, indicate how many repeat units per polymer for homopolymers. In the case of a copolymer of two monomers, the ratio is monomer_1:monomer_2.
Other types may be selected. Be sure to select correct units, if applicable.
	* b.	Defining ( ). The “Defining” indicator is used for designating a property as one that is unique to this particular polymer.  
11.	Idealized Structure – Only polymers with a known chemical structure with defined ends, attachment points, and repeating units will receive a UNII. Use the chemical drawing window and tools to create the primary structure of the polymer. Click on Generate SRUs button   when finished. This will populate the Structural Units section.
	* a.	You may use representative chain structure. 
	* b.	Place repeat units in brackets. For consistency, label structure repeating unit (SRU) subscripts consecutively using uppercase alphabet letters, A, B, C, … Z. 
	* c.	Use free sites to show the possible sites of substitution and pendant groups (are any group or substituent on the repeat unit). To create free sites:
		* * i.	 Bring the cursor to the site. Do not select or click on it. The site should become <font color="green">**bright, lime green.**</font> 
		* * ii.	Use the keyboard and hold Shift and * together. If needed, draw the pendant group with a free site in the window and add brackets.
Note: It may be easier to draw the structure in your own preferred chemical drawing tool and [import the structure](https://github.com/ncats/gsrs3-main-deployment/wiki/User-Guide#import-structure). The idealized chemical structure should have the components list below defined. 
12.	**Structural Units** – Automatically populates based inputted information from Idealize Structure section after clicking Generate SRUs. Edit the fields if needed.
	* a.	SRU Type. This field is autogenerated. It indicates that the specified chemical feature of the polymer is an end group, fragment, moiety, or SRU:Head-to-tail group. Confirm that it is correct. Click on the drop-down menu to change.
	* b.	Label. For consistency, label SRU subscripts consecutively using uppercase alphabet letters: A, B, C, … Z.
	* c.	Attachment count – Autogenerated. Can not change.
	* d.	Amount - Click on the plus sign next the word amount  . A parameters window will open. Set the type, units, and amount. Click Save.
		* * i.	DEGREE OF POLYMERIZATION for structural repeat units and Units = PER POLYMER
		* * ii.	DEGREE OF SUBSTITUTION for substituents/pendant groups and Units = PER REPEAT UNIT
		* * iii.	Amount could be the average amount, low/high range, or low/high limit. 
	* e.	Connectivity - Automatically populates. 
The syntax is written as Label_SRUHead-Label_SRUTail and delimited by a semi-colon [;]. For example, 
	A_R1-A_R2; means:
		A is the label,
		R1 is the Head connection point,
		R2 is the Tail connection point,
		and R1 connects to R2.
13.	For Agent, Structural, and Physical Modifications – See Protein Registration Instructions for Modifications. 
**Note**: There are cases where the polymer is post-modified in a manufacturing process and thus, creates a unique polymer. Capture this information here. [SUCCINOGLYCAN (AGROBACTERIUM TUMEFACIENS)](https://gsrs.ncats.nih.gov/ginas/app/ui/substances/674ece6d-147e-4fa1-93b9-bfe021acd443) is an example an organism synthesizes the polymer and then it further processed using a purification step. 
14.	**Properties** – Add physical and chemical properties to help distinguish this polymer from another. Click on the Add Properties (+) button to expand the section. Usually, the average molecular weight is added. 
	* a.	**Name** – Click on the drop down menu and select a property term.
	* b.	**Property Type** – Click on the drop down menu and select the type of property. Common types are physical, chemical, and biological.
	* c.	**Defining** - Use the  Defining ( ) check box to indicate the property is unique to this particular polymer.  
	* d.	**Reference Substance**
	* e.	**Parameters** – Parameters are the conditions (e.g., temperature, pressure) at which the property was measured. Leave blank if not available. Click on the plus-sign icon (+). An Add Parameter window will pop-up. Enter the amount and click Save.
	* f.	Amount. Enter the value of the property. Click on the Type drop down menu to view prepopulated choices. The amount type should be Mol Ratio or Weight Ratio. Enter the amount and units. Click Save.
		* i.	The amount parameters could be the average amount, low/high range, or low/high limit. 
		* ii.	Units. The units should be per polymer for homopolymers and no units for copolymers. **Note that ratios do not have units.**

15.	 **VALIDATE FOR SUBMISSION**. Click **Validate for Submission**. Review and address all warning messages and error messages. Warning messages may be dismissed if the entry was intentional. Errors must be addressed.
16.	If there are no issues with your submission, the message will appear at the top stating, “Substance is Valid. Would you like to submit?” 
17.	 **SUBMIT**. Click the Submit icon if you are satisfied with your submission. You may also click the cancel button if you need more time.
18.	A confirmation message stating, “Submission Success” and “Substance was submitted successfully” will appear if the system created a record. Three additional options will appear. You may: Continue editing the record, Go to Browse page, or View substance. You can always go back and edit the record at a later time.

## Nucleic Acid

## Mixture

## Formulation or Substance Grade (Group 1 Specified Substance)

## Group 2 Specific Substance

## Specifications (Group 3 Specified Substance)
Monographs | Pharmacopeia | Impurity specifications

## Manufacturing Process and Synthetic Scheme (Part of Group 4 Specific Substance)
[Full registration instructions here] (https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/Registering%20Synthetic%20Schemes%20GUIDE%20Public%2020251218.docx)

## Concept
A Concept is a substance-like entity in the FDA system that either represents either:
* a real substance with insufficient information for full definition,
* a grouping term for related substances that may be promoted to specific substance records later, or
* useful conceptual placeholder for substance-like ideas that cannot or will not ever have a complete chemical definition but serve important regulatory or indexing purposes.

##


***

# **Appendix**
## Appendix I. Examples of Definitional References

![image](https://github.com/ncats/gsrs3-main-deployment/blob/main/docs/images/user_guide_Folder/Definitional%20References.png)





