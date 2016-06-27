**POST /account**:

Using a document-store, the following values are collected for storage with the following structure (client POST will exclude the i) created_time property since this value is server-generated, and ii) nesting the profile properties in a nested account_profile array since the /account will manage nesting/ancestoring):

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
The account_profile is an array because historical versions are persisted to avoid duplicating this data in transaction records (transactions will simply reference the relevant account_profile object). In a column type storage solution such as Datastore, the properties are separated into 2 separate [kinds](https://cloud.google.com/datastore/docs/concepts/entities#kinds_and_identifiers): account_auth & account_profile, where [entity groups](https://cloud.google.com/datastore/docs/concepts/entities#entity_groups) are formed by designating account_profile entities as [children](https://cloud.google.com/datastore/docs/concepts/entities#ancestor_paths) of account_auth (account & password) records.