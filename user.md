# user

***

|COMMAND   |FUNCTION|
| ---------|:-------------| 
|GET          |get all rows from tbl_user |
|GET:id       |get rows from tbl_user by id as parameter|
|GET/kategori |get rows from tbl_user with specific category| 
|POST         |post rows to tbl_user| 
|PUT          |update rows from tbl_user|
|DELETE       |delete rows from tbl_user|

## get
url
> /users


hasil
```
{
    "status": "success",
    "detail": [
        {
            "id": "25ddd437-cfcb-11e5-9baf-00269e3e",
            "id_kat_user": "6ef3ce8d-ce5e-11e5-9fa8-00269e3e",
            "email": "tsabitghazwan",
            "username": "tsabitg23",
            "password": "za",
            "nama_asli": "bit",
            "tgl_lahir": "2016-02-09T17:00:00.000Z",
            "pekerjaan": "hahahi",
            "foto_profile": "alshdaldl",
            "jurusan_favorite": "TKJ",
            "reputasi": "best",
            "kategori": "user"
        },
        {
            "id": "52770570-cfcb-11e5-9baf-00269e3e",
            "id_kat_user": "6ef3ce8d-ce5e-11e5-9fa8-00269e3e",
            "email": "bita",
            "username": "zacky",
            "password": "asdjlak",
            "nama_asli": "sljdasdjal",
            "tgl_lahir": "2016-02-08T17:00:00.000Z",
            "pekerjaan": "biti",
            "foto_profile": "askdjasdjl",
            "jurusan_favorite": "TKJ",
            "reputasi": "sjj",
            "kategori": "user"
        }
    ]
}
```
## GET : id

url
> /users/[idvalue](#)

contoh
/users/25ddd437-cfcb-11e5-9baf-00269e3e

hasil
```
{
    "status": "success",
    "detail": [
        {
            "id": "25ddd437-cfcb-11e5-9baf-00269e3e",
            "id_kat_user": "6ef3ce8d-ce5e-11e5-9fa8-00269e3e",
            "email": "tsabitghazwan",
            "username": "tsabitg23",
            "password": "za",
            "nama_asli": "bit",
            "tgl_lahir": "2016-02-09T17:00:00.000Z",
            "pekerjaan": "hahahi",
            "foto_profile": "alshdaldl",
            "jurusan_favorite": "4986e652-ce86-11e5-9fa8-00269e3e",
            "reputasi": "best",
            "kategori": "user"
        }
    ]
}
```

## GET ?kategori

url
> /users?kategori=[value](#)

contoh
/users?kategori=admin

hasil

```
{
    "status": "success",
    "detail": [
        {
            "id": "1a0448c1-cfe8-11e5-9baf-00269e3e",
            "id_kat_user": "d4849144-cbbc-11e5-86b1-00269e3e",
            "email": "tsabitg",
            "username": "NoMercy",
            "password": "d6f199905441fd630854d27b41ff278f",
            "nama_asli": "mery",
            "tgl_lahir": "2016-02-08T17:00:00.000Z",
            "pekerjaan": "ibu rumah tangga",
            "foto_profile": "ksdjskdjskd",
            "jurusan_favorite": "TKJ",
            "reputasi": "good",
            "kategori": "admin"
        }
    ]
}
```