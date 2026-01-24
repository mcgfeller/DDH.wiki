# Abstract Schema: Financial Values at Rest and on the Move

These are the core financial objects - values, where they are, and how they come into existence, are exchanged, and disappear. The basic model is quite abstract: for example, a share in a safekeeping account is a Value (subclass Position) residing at an Account, with an optional intermediate parent portfolio and an ultimate parent Bank (which may be the Supplier). 

The principal mechanism for creating or consuming value is a ValueFlow, which moves something from one value to another. The common case is a single Cashflow, which moves cash into an account. Multiple ValueFlows are part of a ValueStream. ValueStreams have ValueFlows at certain times; the times may be regular intervals (like a Salary, hopefully, or a rental payment). They can also be variable (the amount may change), discrete (no interval, but pre-defined dates), or subject to a condition. 

With a few objects, anything from a salaried job, a rent, a mortgage payment, a share paying dividends, or a financial or real option may be modelled. 

<img width="1068" height="1031" alt="image" src="https://github.com/user-attachments/assets/fdcf2ebf-a7bc-43e4-8370-08f62057d12d" />

