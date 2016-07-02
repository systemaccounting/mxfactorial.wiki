### POST /account

In a document-store, the following values are collected for storage with the following structure (POST from client excludes the created_time property since this value is server-generated, and nesting the profile properties in an account_profile array since the /account service will manage nesting/ancestoring):

```
{
  "account": "",
  "password": "",
  "account_profile": [
    {
      "created_time": "2016-06-07T07:00:00.000Z",
      "first_name": "",
      "middle_name": "",
      "last_name": "",
      "date_of_birth": "",
      "email_address": "",
      "street_number": "",
      "street_name": "",
      "unit_number": "",
      "floor_number": "",
      "city": "",
      "county": "",
      "district": "",
      "state": "",
      "region": "",
      "province": "",
      "territory": "",
      "postal_code": "",
      "country": "",
      "user_home_latlng": "",
      "telephone_country_code": "",
      "telephone_area_code": "",
      "telephone_number": "",
      "occupation": "",
      "industry": ""
    }
  ]
}
```
account_profile is an array because historical versions are persisted to avoid duplicating the data in transaction records (rather than including the account_profile properties, transactions will reference the related account_profile object). In a column type storage solution such as the Datastore, the properties are separated into 2 separate [kinds](https://cloud.google.com/datastore/docs/concepts/entities#kinds_and_identifiers): account_auth & account_profile, where [entity groups](https://cloud.google.com/datastore/docs/concepts/entities#entity_groups) are formed by designating account_profile entities as [children](https://cloud.google.com/datastore/docs/concepts/entities#ancestor_paths) of account_auth (account & password) records.

### POST /transact

A **[bid](https://en.wikipedia.org/wiki/Bid_price)** is measured when the *db_time* property receives a datetime value from a debiting account, but is **NOT** received by the *cr_time* property from a crediting account (1/2 of a spacetime split identifying the location of a [potential](https://en.wikipedia.org/wiki/Electric_potential)).

An **[ask](https://en.wikipedia.org/wiki/Ask_price)** is measured when the *cr_time* property receives a datetime value from a crediting account, but is **NOT** received by the *db_time* property from a debiting account (another potential half of a spacetime split).

A **[4D null vector](https://en.wikipedia.org/wiki/Minkowski_space#Causal_structure)** of *risk-free* value is measured when the *db_time* **AND** *cr_time* properties of a **[transaction](https://en.wikipedia.org/wiki/Action_(physics))** receive datetime values from **[a pair](https://en.wikipedia.org/wiki/Spacetime_algebra#Spacetime_split)** of debiting & crediting accounts.

For security, transaction property values are immutable. A transaction has the following structure after its execution by both parties:

```
{
  "db_author": "John",
  "cr_author": "David",
  "rejection_time": "2016-06-27T23:42:10.307Z",
  "expiration_time": "2016-06-27T23:42:10.307Z",
  "db_time": "10:01",
  "db_latlng": "40.7128,74.0059",
  "cr_time": "10:02",
  "cr_latlng": "40.7128,74.0059",
  "transaction_item": [
    {
      "db_account": "John",
      "cr_account": "David",
      "quantity": "1",
      "units_measured": "2",
      "unit_of_measurement": "liter",
      "value": "3",
      "name": "Milk"
    },
    {
      "db_account": "John",
      "cr_account": "David",
      "quantity": "1",
      "units_measured": "1",
      "unit_of_measurement": "loaf",
      "value": "5",
      "name": "Bread"
    },
    {
      "db_account": "John",
      "cr_account": "StateOfCalifornia",
      "quantity": "1",
      "units_measured": "1",
      "unit_of_measurement": "tax",
      "value": "0.72",
      "name": "Sales Tax"
    }
  ]
}
```
The db_time & cr_time property values are server-generated timestamps produced when users password-approve a transaction. The db_latlng & cr_latlng property values record the [spatial coordinate](http://www.w3schools.com/html/html5_geolocation.asp) of users at the time of transaction. For the purpose of immutability, the db_time, cr_time, db_latlng, and cr_latlng properties do not exist within a transaction record until the value they record is generated.

Common question: Why are account values repeated between author & account properties? 
Answer: Account balances are computed by referencing the db_account & cr_account properties. Since recipients may vary across the cr_account properties of transaction_item entities (e.g. observe the StateOfCalifornia value for the 3rd object in the transaction_item array above), a separate pair of db_author & cr_author properties are necessary to identify the accounts responsible for *authorizing* their involvement in a transaction.

In a wide column storage solution such as Datastore, the properties are separated into 4 separate [kinds](https://cloud.google.com/datastore/docs/concepts/entities#kinds_and_identifiers): transaction, transaction_debitor (db_time, db_latlng), transaction_creditor (cr_time, cr_latlng), and transaction_item, where [entity groups](https://cloud.google.com/datastore/docs/concepts/entities#entity_groups) are formed by designating transaction_debitor, transaction_creditor, and transaction_item entities as [children](https://cloud.google.com/datastore/docs/concepts/entities#ancestor_paths) of transaction records.