Walled Garden
-------------

Walled Garden is the API available to Data Apps. Its main service is to load and store data belonging to users, and to request services from other Data Apps. This is the main API for data; it orchestrates the data flow to and from the DDH. 

  

Market
------

Market is the API for the UI to select Data Apps. It presents descriptions, labels, contracts, relationships of Data Apps. 

### Entities

*   Categories
*   Data Apps
    *   Labels, including Privacy Flags
    *   Requirements
    *   Contracts
    *   Relationships

### Services

*   Categories / GET → List all categories with descriptions
*   DataApps / GET query or POST query → List all Data Apps, scrollable
*   Recommended / GET query or POST query → List all Data Apps, by Recommender,  scrollable
*   DataApp/id → all attributes



Engagement 
-----------

Engagement is the API for the user (in the UI) to engage with a Data App. A user enters a contract, parametrizes (as far as it is necessary for the contract), and gives consents. 

### Entities

*   Data Apps
    *   Contract
    *   Consents

[[Service DApps|Service DApps]]
---------------


