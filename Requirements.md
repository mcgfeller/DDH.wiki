There are some high-level requirements, which are used to classify existing platforms. There are other types of platforms, which do neither aim nor need to fulfill these requirements; see [Types of Platforms](434991142.html) for a taxonomy. 

The goal is to state high-level requirements to achieve _completeness of vision_ (in the sense of the [Gartner Magic Quadrant](https://www.gartner.com/en/documents/3956304/how-markets-and-vendors-are-evaluated-in-gartner-magic-q)). 

It is important to note that these requirements try not to prescribe an architecture, although they impose some constraints (e.g., event-driven API). 

Vision
======

The complete vision of the DDH encompasses the following elements: 

An **Organization**

*   that uniquely identifies data and assigns it to its owner
*   check access and protects data, and makes it sharable
*   that enables and curates data standards, using the [Federated Data / Common Core](https://ict.swisscom.ch/2016/06/digital-essence/) approach

A **Market**

*   for data
*   for Data Apps

A **Clearing House**

*   for contracts and billing
*   enabling auditing

A **Secure Infrastructure**

*   for user interaction
*   execution environment for Data Apps

Simplicity and Ecosystem
------------------------

The requirements of the platform should be simple, yet provide for composability. The power of the Hub is contributed by the ecosystem, not by the platform itself. Namely, all data contributions, transformations, and insight come from Data Apps. 

Technical Requirements
======================

General
-------

*   API-driven: All functionalities must be available through APIs, none of them should be GUI-only.
*   Native Web APIs should be used, with some thought given to their evolution.
    *   This calls for a standard way to identify each data item, for example, using a URI. See [Data Modelling](#RequirementsforaDigitalDataHubPlatform-DataModelling). 
*   Scalability: The platform should have the potential to scale up to the population of Switzerland, and to all major companies and 50% of the SMEs
    *   Media (video, etc.) are not a target, so Youtube-level storage scaling is not a primary concern. 
*   High-frequency (observing) data moves should be event-driven (this is probably both an API requirement and a consequence of scalability). See also [APIs and Events](https://api-university.com/blog/apis-and-events-are-the-hands-and-eyes/). 

Data Modelling
--------------

Identifiers describe how a data item is named. Schemas describe how a  data item's content is structured. 

### Standards Schemas

I believe in the utility of well-structured data and in the necessity to know the data in order to protect it (it is too easy to hide personal data in unstructured data). However, the world is a wild place. Open Banking is taking off only after standards have been established, so they are important. 

I envision a **dual-tree scheme**, for data defined by a contributing organization and data following standards defined by the hub. 

*   Provide for loosely structured data, with an identifier and perhaps some tags (**org tree**, org is the originator of the data)
*   Provide for data structured according to an organization's scheme (org tree)
*   Provide for data structured according to a standard, which may be partial or [federated](https://ict.swisscom.ch/2016/06/digital-essence/) (**hub tree**)

Data Apps should be able to translate data between such schemes. This is a benefit of the ecosystem - the organization and growing standardization are expected to be provided by interested parties, not necessarily by the hub operator. 

Data leaving the hub should be strictly compliant to a schema, so the risk of hiding personal data is minimized (however, it is sill possible to use advanced concealing techniques, i.e., embed the information as an invisible watermark into an image). 

### Identifiers

Data Items should be individually addressable by **keys**. In a REST-API world, the keys should map to a URI.

The owner of the data should be part of the key, designated by its principal. 

Consent should be grantable on any key level behind the owner identifier.

See [Key Concepts: Trees, Keys, and Access Control](387684633.html) for details.

Data Apps
---------

Data Apps set the DDH apart from simple producer-consumer flows. Basically, every organization can contribute Data Apps that contribute, transform, and analyze data. They are the primary means to create value from data. They are also the primary means for data ingress and transmission of transactions. 

The DDH must provide a highly constrained, secure environment to run data apps, so they won't have unauthorized access or can publish data derived from data to which they don't have full rights. Yet the environment must be flexible and foster creativity. In particular, Data Apps must be able to work in the _background_ (periodically based on a subscription, or event-driven) without the user's presence. 

Good programmers working in any organization must be able to develop Data Apps, using Open Source environments and tool. No very specialized or advanced knowledge should be required - as this would severely limit the potential participants of the eco system. In particular, Data Apps should be able to work with data in a common form, e.g., JSON. 

### Data App Store

There must be a store-like facility where users can find Data Apps and connect to them. 

Privacy by Design
-----------------

[Privacy by Design](https://en.wikipedia.org/wiki/Privacy_by_design) is based on seven _foundational principles:_

1.  Proactive not reactive; preventive, not remedial
2.  Privacy as the default setting
3.  Privacy embedded into design
4.  Full functionality – positive-sum, not zero-sum
5.  End-to-end security – full lifecycle protection
6.  Visibility and transparency – keep it open
7.  Respect for user privacy – keep it user-centric

A Data Hub as a collection of data obtained for later sharing may per se be contradict data frugality and purpose limitation. Ther user-centricity and full functionality outweigh this concern: The Data Hub is an open-purpose system, the purpose of sharing data is not known beforehand. Piecemeal sharing means that obtaining and sharing data may not occur together. 

  

Privacy & Security
------------------

As the user gives consent to organizations to use data, it becomes the responsibility of these organizations to use the data according to the consent. Bitsabout.me declares this to be the responsibility of the organization with whom the user consents to share the data. [Pryv](https://www.pryv.com/data_in_pryv/) delegates cross-account aggregation and consolidation to "middleware". By delegating the responsibility, an ecosystem of Data Apps becomes as weak as its weakest Data App or its provider. Therefore, Data Apps should be forced to abide by the privacy by design rules. 

There are basically two models for running Data Apps:

1.  Data Apps run anywhere, and access hub data through the API. Once they obtain data, the Data Hub no longer has control over it. 
2.  Data Apps run in a _"walled garden",_ whose entry and exits (ports) can be restricted and monitored. Privacy can be compromised by side doors; and improper combination and attribution of data. 

Only the 2nd approach has a chance to control access as long as the data doesn't leave the "walled garden". 

There are further requirements we'd like to enforce:

*   Data owned by a principal should be isolated from other principals (store isolation). 
    *   Because Data Apps must work without the user being present, this precludes the user from signing in to provide the key (as it is currently done in Bitsabout.me). 
*   It must be possible to grant anonymous access to data. The anonymization must be good enough to avoid re-identification.
*   It must be possible to send data pseudonymously and receive back results. The pseudonymization must be good enough to avoid re-identification.
    *   If identity is revealed (e.g., to enter a contract) afterward, this transaction must be independent of the previous pseudonymous request, so coincidental data (part of the pseudonymous request, not of the contract) is not revealed.

  

Concepts such as [differential privacy](https://en.wikipedia.org/wiki/Differential_privacy) (for the anonymous contribution of data for statistics collection) and [confidential computing](https://www.ibm.com/cloud/learn/confidential-computing) (for analysis without revealing of identity) should be investigated. However, the environment for Data Apps must still be simple and versatile enough so that average developers in startups can use it. 

I don't think the security requirements need to be on the counter-espionage level; however, _massive thefts_ of private data would destroy the reputation immediately (they correspond to the _maximum credible accident_ in nuclear energy, but seem to occur more frequently). 

Standards
---------

*   The B2B2B Hub should be compliant with the **[IDSA RAM](https://www.internationaldataspaces.org/wp-content/uploads/2019/03/IDS-Reference-Architecture-Model-3.0.pdf)**. 
*   The B2B2C Hub should implement the **[MyData Operator](https://mydata.org/wp-content/uploads/sites/5/2020/04/Understanding-Mydata-Operators-pages.pdf)** stack.

I'm leaning towards the much simple MyData Operator stack, but IDSA may be a benefit in some scenarios. 

In general, while I'd want to be _the_ _hub_ for Switzerland, I think federated access to other hubs might be required (**interoperability**). I need to study MyData and IDSA to see their capabilities. 

  

Business and Marketing Requirements
===================================

*   If the core platform is open source, it helps to build trust. 
    *   Note that voting systems (Post, Canton of Geneva) have come under attack because they were not open source; once source code was revealed, weaknesses were found quickly. 
*   Simplicity and openness towards different programming models are also important. 

Capabilities
============

These Capabilities form the Clearing House required to run the DDH:

*   Onboarding
*   Contracting, Billing (Swisscom FAB)
*   Auditing (all accesses and data manipulations must be logged for auditing)