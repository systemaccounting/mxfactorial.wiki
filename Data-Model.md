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
account_profile is an array because historical versions are persisted to avoid duplicating the data in transaction records (rather than including the account_profile properties transactions will reference the related account_profile object). In a column type storage solution such as the Datastore, the properties are separated into 2 separate [kinds](https://cloud.google.com/datastore/docs/concepts/entities#kinds_and_identifiers): account_auth & account_profile, where [entity groups](https://cloud.google.com/datastore/docs/concepts/entities#entity_groups) are formed by designating account_profile entities as [children](https://cloud.google.com/datastore/docs/concepts/entities#ancestor_paths) of account_auth (account & password) records.

### POST /transact

Transaction records are immutable.
Without requiring immutability, however, a transaction has the following structure after its execution by both parties:

```
{
    "db_author": "John",
    "cr_author": "David",
    "db_time": "10:01",
    "db_latlng": "40.7128,74.0059",
    "cr_time": "10:02",
    "cr_latlng": "40.7128,74.0059",
    "transaction_item" : [
        {"db_account": "John",
         "cr_account": "David",
         "quantity": 1,
         "units_measured": "2",
         "unit_of_measurement": "liter",
         "value": 3,
         "name": "Milk"
        },{"db_account": "John",
         "cr_account": "David",
         "quantity": 1,
         "units_measured": "1",
         "unit_of_measurement": "loaf",
         "value": 5,
         "name": "Bread"
        },{"db_account": "John",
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

Enforcing immutability requires breaking a transaction into 3 separate objects.

i) The transaction object, numerically-keyed:
```
{
  "db_author": "John",
  "cr_author": "David",
  "rejection_time": "2016-06-27T23:42:10.307Z",
  "expiration_time": "2016-06-27T23:42:10.307Z",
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

Common question: Why are account values repeated between author & account properties? 
Answer: Account balances are computed by referencing the db_account & cr_account properties. Since recipients may vary across the cr_account properties of transaction_item entities (e.g. observe the StateOfCalifornia value for the 3rd object in the transaction_item array above), a separate pair of db_author & cr_author properties are necessary to identify the accounts responsible for *authorizing* their involvement in a transaction.

ii) the transactionDebitor object, numerically-keyed and containing a reference to the relevant transaction record:
```
{
  "transaction_ref": "",
  "db_time": "2016-06-27T23:54:24.389Z",
  "db_latlng": "40.7128,74.0059"
}
```
where db_time is the server-generated timestamp produced when the debitor password-approves a transaction, and db_latlng is the debitor's [spatial coordinate](http://www.w3schools.com/html/html5_geolocation.asp), 

iii) the transactionCreditor object, also numerically-keyed and containing a reference to the relevant transaction record:
```
{
  "transaction_ref": "",
  "cr_time": "2016-06-27T23:54:24.389Z",
  "cr_latlng": "40.7128,74.0059"
}
```
where cr_time & cr_latlng serve the same purpose as db_time & db_latlng, but for the creditor. 

In a wide column storage solution such as Datastore, the properties are separated into 4 separate [kinds](https://cloud.google.com/datastore/docs/concepts/entities#kinds_and_identifiers): transaction, transaction_debitor, transaction_creditor, and transaction_item, where [entity groups](https://cloud.google.com/datastore/docs/concepts/entities#entity_groups) are formed by designating transaction_debitor, transaction_creditor, and transaction_item entities as [children](https://cloud.google.com/datastore/docs/concepts/entities#ancestor_paths) of transaction records.