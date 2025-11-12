
```mermaid
graph TB
  %% Top: UI and BFF
  subgraph UI_TOP["UI"]
    direction LR
    UI["UI (Browser)"]
  end
  UI --> BFF["Backend for Frontend"]

  %% Middle row: Walled Garden (left) and External services (right)
  subgraph MIDDLE_ROW["Platform"]
    direction LR
    %% Walled Garden box (left)
    subgraph WALLED_GARDEN["Walled Garden"]
      direction TB

      subgraph DAPPS_GROUP["DApps"]
        direction LR
        DApp1["Service: DApp 1"]
        DApp2["Service: DApp 2"]
        DAppn["Service: DApp n"]
      end

      SysDapp["Service: System DApp<br/>Provides: Recommender"]
      Market["Service: Market API<br/>Provides: Catalog, Search, Recommender"]
      DAPPAPI["Service: DAPP API<br/>Provides: Key CRUD, Access, Consents,<br/>DApp Execution Delegation"]
      SubAPI["Service: Subscription API<br/>Provides: Principal subscriptions to DApps"]
    end

    %% External services column (right)
    subgraph EXTERNAL_SERVICES["External Services"]
      direction TB
      Identity["Service: Identity<br/>Provides: Principals, Roles, Profiles"]
      Personal["Service: Personal Data Store<br/>Provides: Storage, Consent/Sharing"]
      Storage["Service: Storage<br/>Provides: Key-Document"]
    end
  end

  %% Primary connections (following the sketch)
  BFF --> Market
  BFF --> DAPPAPI
  BFF --> Identity

  Market --> SysDapp
  SysDapp --> Market
  Market --> DAPPAPI

  DAPPAPI --> DApp1
  DAPPAPI --> DApp2
  DAPPAPI --> DAppn

  DApp1 --> SubAPI
  DApp2 --> SubAPI
  DAppn --> SubAPI
  SubAPI --> DAPPAPI

  DAPPAPI --> Personal
  Personal --> Storage

  BFF -.-> Personal
```