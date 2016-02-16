# Content

---


| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 
|GET      	|get all rows from tbl_konten		 			  	| 
|GET?id     |get specific row from tbl_konten id as parameter 	| 
|POST 		|post data to tbl_konten    					 	| 
|PUT 		|update rows from tbl_konten						|
|DELETE		|delete rows from tbl_konten						|

---

## GET

url

> /contents

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "3a568932-d0ae-11e5-b24a-00269e3e",
    "id_kat_konten": "e8006ec6-cbbf-11e5-86b1-00269e3e",
    "id_user": "735d6e15-ce7b-11e5-9fa8-00269e3e",
    "tgl_posting": "2016-02-15T17:00:00.000Z",
    "judul": "berita kepada kawan",
    "isi": "askdjalsdjadljsdlyjsljdlajdslkjdlajkdsaldja",
    "status": ​1,
    "konten": "berita",
    "penulis": "lasdlashj"

},
{

    "id": "2f94ceac-cfe7-11e5-9baf-00269e3e",
    "id_kat_konten": "1523db78-cbc3-11e5-86b1-00269e3e",
    "id_user": "735d6e15-ce7b-11e5-9fa8-00269e3e",
    "tgl_posting": "2016-02-08T17:00:00.000Z",
    "judul": "I made ",
    "isi": "hasthsadjaldjl",
    "status": ​1,
    "konten": "jabatan",
    "penulis": "lasdlashj"

}

]

}
```


## GET ? ID

url

> /contents?id=[idvalue](#)

contoh
/contents?[id=2f94ceac-cfe7-11e5-9baf-00269e3e](#)

```
{

    "status": "success",
    "detail": 

[

        {
            "id": "2f94ceac-cfe7-11e5-9baf-00269e3e",
            "id_kat_konten": "1523db78-cbc3-11e5-86b1-00269e3e",
            "id_user": "735d6e15-ce7b-11e5-9fa8-00269e3e",
            "tgl_posting": "2016-02-08T17:00:00.000Z",
            "judul": "I made ",
            "isi": "hasthsadjaldjl",
            "status": ​1,
            "konten": "jabatan",
            "penulis": "lasdlashj"
        }
    ]

}
```

