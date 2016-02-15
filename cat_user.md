# Cat_user

***

|COMMAND   |FUNCTION|
| ---------|:-------------| 
|GET       |get all rows from tbl_kat_user |
|get by id |get rows from tbl_kat_user by id as parameter| 
|POST      |post rows to tbl_kat_user| 
|PUT       |update rows from tbl_kat_user|
|DELETE    |delete rows

## get
url
> /cat_user


hasil
`{
    "status": "success",
    "detail": [
        {
            "id": "6ef3ce8d-ce5e-11e5-9fa8-00269e3e",
            "kategori": "user"
        },
        {
            "id": "d4849144-cbbc-11e5-86b1-00269e3e",
            "kategori": "admin"
        }
    ]
}`