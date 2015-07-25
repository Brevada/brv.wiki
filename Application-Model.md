![Model](http://ibin.co/29s1D8lFolcx)

### Company
Company represents the paying entity and top-level administrator. In a franchise or chain, the company is the administrative body. E.g. McRonalds Inc. is the company and is made up of X number of locations. Each company is described by one [Company Category](https://github.com/RobbieGoldfarb/brv/wiki/List-of-Company-Categories) and multiple [Company Keywords](https://github.com/RobbieGoldfarb/brv/wiki/List-of-Company-Keywords).

Database Table: [`companies`](https://github.com/RobbieGoldfarb/brv/wiki/Database#companies)

### Store
Store represents the individual location, hotel or restaurant. Each store has a Brevada URL which can be accessed to provide feedback.

Database Table: [`stores`](https://github.com/RobbieGoldfarb/brv/wiki/Database#stores)

### Account
An account is the username/password pair which is provided to an individual to access Brevada services. An account can be linked to a Company or Store. If linked to a Company, the account can access all stores belonging to the company. If linked to a Store, the account can only access the individual store and is not privy to company information or data/statistics.

Database Table: [`accounts`](https://github.com/RobbieGoldfarb/brv/wiki/Database#accounts)