# Abstract
Many open data implementations are the result of good management and their policies. But any good policy can be modified by a change in management. To make good policy permanent, the policy must be made into a law. The law must cover just enough detail to establish a framework that the open data implementation can be built upon.

# Project Repository https://github.com/opendatainitiative/opendatalegislation

# Objectives broken down into two parts:
* Existing Open Data Legislation with analysis (index)
* Model Open Data Legislation (how-to, implementation)
 
# Existing Open Data Legislation
* Index found here https://opendatainitiative.github.io/legislation
* List sourced from https://openstates.org/ , http://www.loc.gov/law/help/guide/states.php , and http://www.opendatapolicies.org/browse/by-date/
* There are many legislation sources that many change, so we must document the source, and copy open data legislation to our github index, so the legislation can be used by users and analysis can be documented. Perhaps we could spin off a open data index project and partner with Sunlight Foundation on the opendatapolicies.org site?
* We create a subset index of the transparency policies found in the Transparency Report project. Transparency report scores the implementation of open data portals. **The open data legislation project scores the policy and law that governs the open data portals.**
  * new transparency scoring that can be added to that project
    * 10% pension liabilities (most portals exclude this critical data)
    * 10% salary with explanation and comparison to similar roles in the same region private sector
    * 40% 2016 PIRG features, Page 32, 100 points from 12 reviewed areas with checkbook features accounting for 40% of the score [PIRG 2016 report](https://uspirg.org/reports/usp/following-money-2016-0)
    * 40% ODI 5 transparency metrics with details for each (focus on policy, this likely will need to be adjusted for overlap with 2016 PIRG)
* **Criteria for open data legislation scoring**
  * 20% does the policy establish a data leadership role or board with independence from the administrative branch? 
  * 10% Are the leadership responsibilities defined in order to preserve oversight over the administration?
  * 10% is the policy published with versioning
  * 10% is the law signed
  * 50% model attributes ([use the model legislation part of this project](https://github.com/opendatainitiative/opendatainitiative.github.io/wiki/Open-Data-Legislation-Project#model-open-data-legislation))
* Each separate piece of legislation in the index displays a number of fields to explain what the legislation represents along with the score of how complete it is.
  * Title
  * Source
  * Sponsors
  * Status
  * Score
  * Related Legislation
  * Summary
  * Bill Text


## Ohio 
* Go to Ohio Treasury office to hold webinar discussion with Buckeye Institute on financial transparency legislation. Scheduled for 29 Jan 2018. Review here https://opendatainitiative.github.io/events/2018-01-29-ohio-townhall/
* Hold ohio legislation and open data legislation project discussion right after Ohio webinar on open source collaboration on financial transparency legislation. How to get through legislature, how to write, how testify, experiences documented as reference. Find agenda here https://docs.google.com/document/d/1bvIlctsYC6KpTrsRikQlwRO_0UT67TH8j5QrBHD5OkQ/edit?usp=sharing
* We can use DataOhio as a starting point for development
* 2013 introduced http://www.ohiohouse.gov/republicans/press/reps-duffey-hagan-discuss-dataohio-initiative-to-increase-transparency-modernize-government
* [https://www.legislature.ohio.gov/legislation/legislation-summary?id=GA132-HB-3 Ohio GA132 House Bill 3]
* [http://www.ohiohouse.gov/mike-duffey/press/dataohio-reintroduced-to-encourage-public-record-data-online DataOhio re-introduced, transparency legislation that twice passed the Ohio House and which seems to have inspired Governor Kasich to follow suit with government data initiatives in his proposed budget]
  * DataOhio legislation has past house twice, failed in senate
  * The house finance committee has it right now  and it has been mired on the policy and limited budget $300K available
  * Now that the state budget process has been completed, DataOhio is a top ten bill
  * The bill sets up the board, office, and grant program. Likely with private partners.
  * 13 dec 2017 out of finance committee and passed house https://www.legislature.ohio.gov/legislation/legislation-summary?id=GA132-HB-3
  * Legislation text http://search-prod.lis.state.oh.us/solarapi/v1/general_assembly_132/bills/hb3/RH/01?format=pdf
  * Next step for GA132 HB-3 is to be taken up by the Ohio Senate

## California
* Find here a collection of references for right now. As we get organized, this page will reflect that.
* Cal Policy Center Transparency post from 2017 http://californiapolicycenter.org/transparency-many-ways-to-put-your-agencys-budget-online/
* California Public Records Act of October 10, 2015 https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=201520160AB169
  * State Analysis https://leginfo.legislature.ca.gov/faces/billAnalysisClient.xhtml?bill_id=201520160AB169
  * Open Data Transparency using CA 2015 AB169
    * Government finances highlight the baseline for effective governance. Maintaining open finance data makes that effective governance possible. Past efforts at publishing government budgets have made information irregularly available. By adopting CAFR (Comprehensive Annual Financial Report) standards supported by the GASB (Government Accounting Standards Board), governmental entities can ensure that public will receive regular, well understood finance details. By California law, California Public Records Act 2015 AB169, any data to be be publicly available is required to follow four directives.  
    * Local California municipal laws should not only follow these four directives, but also include basic implementation details I have included below:
    * By directive 1 of CA 2015 AB169: Is retrievable, downloadable, indexable, and electronically searchable by commonly used Internet search applications. This directive applies to making google and other search engines aware of the open data website, but also configuring the website to support internet search engine indexing. Making data "retrievable, downloadable" must also apply to the open data website supporting the delimited formats csv (comma delimited) and txt (tab delimited) as well as the methods JSON (JavaScript Object Notation) and API (Application Programing Interface). 
    * By directive 2 of CA 2015 AB169: Is platform independent and machine readable. This directive modifies the directive 1 implementation above, mandating that the formats and methods be abstracted from any operating system, programing language, or other rescrictions. The formats and methods available must be self explanatory. 
    * By directive 3 of CA 2015 AB169: Is available to the public free of charge and without any restriction that would impede the reuse or redistribution of the public record. This directive mandates that any restrictions to the Public's data is deemed illegitimate. This does not allow for any limits due to hardship. There may be some modifications to verify here https://leginfo.legislature.ca.gov/faces/billAnalysisClient.xhtml?bill_id=201520160AB169
    * By directive 4 of CA 2015 AB169: Retains the data definitions and structure present when the data was compiled, if applicable. This directive is requiring the data not be modified in such a way that it's original intent is lost or compromised. This will require transparency from and collaboration with the government entity that has created the open data. Perhaps this is where working closely with the GASB will pay the biggest dividends. 
    * We have summarized CA 2015 AB169 into 5 open finance data requirements:
      * Easy to use website with data on all expenditures without restrictions. Without restrictions such as fees, requests for access, or limited explanation of content. 
      * All state and municipal datasets are collated into a single pane, e.g. a One stop database and /or website. 
      * Capacity to download all data in delimited formats (csv and txt) and data interchange methods (JSON and API) allowing for easy manipulation
      * Original intent of the data structures are retained
      * Data schemes and techniques for visualization are provided with the databases. 
    * An open data CAFR applies transparency to public finances. This concept allows the public to truly collaborate with the government.
# Model Open Data Legislation 
* 1H 2018 Project Objectives (proposed)
  * Open Data Legislation Guiding Principals (reasons)
  * Open Data Legislation Framework (key components)
  * Technical Implementation Specifications / Outline (e.g. dataohio board)
  * Implementation Budgeting Guidelines (e.g. competitive bidding driving standardization, reducing costs through automation [yearly audits, FOIA requests], driving down the cost of local governments)
  * Review and contrast published State Open Data Legislation
  * Publish ODI States and Municipal open data legislation with updated revisions at least twice annually
  * Collaborate with Government and Policy organizations
* We collaborate in the open using this wiki, github repository, mailing list discussions, and public meetings. We find experienced people like Duffey and Robb that have been working on the problem of turning good policy into good law. We publish results of our work at least once every six months for public review.

# Principals
* Open Data Legislation must cover just enough detail to establish a framework that the open data implementation can be built upon
* Open Data Legislation is required to make permanent good management practices and policy, so a change in leadership does not change the open data implementation

# Framework
* Define terms
* Define Leadership
* Statewide Uniform Accounting Procedures verses Municipal Independence
* Publishing Data timing and frequency
* Compliance with Quantity and Quality of Data ( 5 by 5)
* Influence of other reporting standards
* Audits

# Implementation
* Open Data implementations require leadership. There must be an empowered, technically experienced individual or group to keep the open data law true to the policy ideals. Ohio has proposed a board, while California has proposed a data officer that reports to the governor. 
* Data Board or Data Officer leadership is accountable for
  * Categories of records are public records by default. Need to set a baseline that all departments can start from.
  * Recommend technology standards. These will be minimum requirements so extra work is not generated. Ability to export records in TXT format with recommended metadata headers. Open data system able to support exporting data through API using shared key. Commercial vendor product and open source project options with some high level recommendation of staffing requirements. 
  * Recommend accounting standards. Utilizing the state accounting system is recommended. Otherwise there must be a minimum set of common terms and fields that the state and municipalities can agree on. These accounting standards set the baseline for reporting and publishing.
  * Recommend metadata standards. The metadata at a minimum define the field headers for the accounting standard fields. 
  * Collaboration and participation with open government open data organizations such as data.gov (Federal GSA), Open Data Initiative, What Works Cities (Sunlight Foundation), and Data Coalition. Encourage representatives to hold board seats, participate in strategy discussions, and help to keep on top of evolving new options. 
  * Make annual recommendations with updates
  * Meet at least 6 times per year with published agendas and meeting results. Follow Robert's rules?
  * Carrot or Stick: Either grant annual funds for annual participation with state open data system or create a certification system that allows publishing for annual compliance.
* An archivist or librarian is accountable for the data publishing. The publishing process must be transparent and not require data modification. 
* Open Data Leadership sets the minimum quality, quantity, and frequency standards. The state departments and municipalities must at least mean the minimum to retain their certification and the ability to be published on the state open data portal. 
* Audits and CAFR reporting TBD

# Implementation Costs and Savings
* Review of likely impacts that can be used to justify open data legislation
* competitive bidding driving standardization. If every new technology contract is a snowflake, then every job will be expensive and slow. Standardization of open data terms, fields, accounting methods, and publishing schedules will allow vendors to create products that can be sold to multiple customers. This will drive down costs.
  * identify example Ohio single technology contracts as examples here
  * analysis of one time costs that could have been eliminated with standards
  * report on likely average cost savings for Ohio technology contracts
* reducing costs through automation [yearly audits, FOIA requests]
  * identify example and average Ohio municipal annual audit costs
  * identify example municipal FOIA requests
  * report on likely costs savings by open data automation replacing these activities 
* driving down the cost of local governments. The smaller municipalities have no buying power with vendors. As the larger organizations drive standardization, the smaller municipalities will benefit with options that did not exist before.
  * identify example small Ohio municipalities that do not have standard financial systems
  * report the likely cost savings between implementing a one off financial system compared to a standardized financial system from above

# Meetings
* We have not started publicly meeting yet. Email the mailing list below your interest and we can schedule a regular time to start meeting. 
* We will always publicly post the meeting agenda and details here.

# Discuss Tools on the Mailing List
* Email Address: [mailto:opendatainitiative@lists.opendatainitiative.io opendatainitiative@lists.opendatainitiative.io]
* Subject: [open data legislation] setting a meeting time
* Message: Let’s start meeting to discuss the project. How about a hangout next Monday at 11am?
* Review the [[MailingListEtiquette]] for more details on using the mailing lists
