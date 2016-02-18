# RESPONSES

---
berisi kumpulan respon yang dilakukan oleh user

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET      		     |get all rows from tbl_konten_respon	 		  			        | 
|GET?id      	     |get rows from tbl_konten_respon with specific id 			        | 
|GET?kategori        |get rows from tbl_konten_respon with specific kategori  	        | 
|GET?konten          |get rows from tbl_konten_respon with specific konten	 	        |
|GET?kategori&konten |get rows from tbl_konten_respon with specific kategori and konten | 
|GET?kategori&id |get rows from tbl_konten_respon with specific kategori and id| 
|GET?kategori&id&konten |get rows from tbl_konten_respon with specific kategori,id,and content|
|POST 	     		 |post data to tbl_konten_respon		    				 	    | 
|PUT 		     	 |update rows from tbl_konten_respon							    |
|DELETE		       	 |delete rows from tbl_konten_respon							    |

---

# GET

url

> /contents/responses

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "636ad751-cfa0-11e5-9baf-00269e3e",
    "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
    "konten": "TKJ",
    "tipe_respon": "komentar",
    "username": "lasdlashj",
    "tgl_respon": "2016-02-01T17:00:00.000Z",
    "isi": "uuaa"

},
{

    "id": "69fe3581-cfcb-11e5-9baf-00269e3e",
    "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
    "konten": "TKJ",
    "tipe_respon": "komentar",
    "username": "zacky",
    "tgl_respon": "2016-02-21T17:00:00.000Z",
    "isi": "hahahaha riman"

},

        {
            "id": "e040d480-cf9f-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "konten": "TKJ",
            "tipe_respon": "attend",
            "username": "lasdlashj",
            "tgl_respon": "2016-02-10T17:00:00.000Z",
            "isi": "hai sayang"
        }
    ]

}
```
---

# GET?id

url

> /contents/responses?id=[idvalue](#)

contoh

/contents/responses?id=636ad751-cfa0-11e5-9baf-00269e3e

hasil

```
{

    "status": "success",
    "detail": 

[

        {
            "id": "636ad751-cfa0-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "konten": "TKJ",
            "tipe_respon": "komentar",
            "username": "lasdlashj",
            "tgl_respon": "2016-02-01T17:00:00.000Z",
            "isi": "uuaa"
        }
    ]

}
```
---

# GET?kategori

url

> /contents/responses?kategori=[kategorivalue](#)

contoh

/contents/responses?kategori=komentar

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "636ad751-cfa0-11e5-9baf-00269e3e",
    "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
    "konten": "TKJ",
    "tipe_respon": "komentar",
    "username": "lasdlashj",
    "tgl_respon": "2016-02-01T17:00:00.000Z",
    "isi": "uuaa"

},

        {
            "id": "69fe3581-cfcb-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "konten": "TKJ",
            "tipe_respon": "komentar",
            "username": "zacky",
            "tgl_respon": "2016-02-21T17:00:00.000Z",
            "isi": "hahahaha riman"
        }
    ]

}
```
---

# GET?konten

url

> /contents/responses?konten=[kontenvalue](#)

contoh

/contents/responses?konten=4986e652-ce86-11e5-9fa8-00269e3e

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "636ad751-cfa0-11e5-9baf-00269e3e",
    "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
    "konten": "TKJ",
    "tipe_respon": "komentar",
    "username": "lasdlashj",
    "tgl_respon": "2016-02-01T17:00:00.000Z",
    "isi": "uuaa"

},
{

    "id": "69fe3581-cfcb-11e5-9baf-00269e3e",
    "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
    "konten": "TKJ",
    "tipe_respon": "komentar",
    "username": "zacky",
    "tgl_respon": "2016-02-21T17:00:00.000Z",
    "isi": "hahahaha riman"

},

        {
            "id": "e040d480-cf9f-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "konten": "TKJ",
            "tipe_respon": "attend",
            "username": "lasdlashj",
            "tgl_respon": "2016-02-10T17:00:00.000Z",
            "isi": "hai sayang"
        }
    ]

}
```
---

# GET?kategori&konten

url

> /contents/responses?kategori=[kategorivalue](#)&konten=[kontenvalue](#)

contoh

/contents/responses?kategori=komentar&konten=4986e652-ce86-11e5-9fa8-00269e3e

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "636ad751-cfa0-11e5-9baf-00269e3e",
    "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
    "konten": "TKJ",
    "tipe_respon": "komentar",
    "username": "lasdlashj",
    "tgl_respon": "2016-02-01T17:00:00.000Z",
    "isi": "uuaa"

},

        {
            "id": "69fe3581-cfcb-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "konten": "TKJ",
            "tipe_respon": "komentar",
            "username": "zacky",
            "tgl_respon": "2016-02-21T17:00:00.000Z",
            "isi": "hahahaha riman"
        }
    ]

}
```

# GET?kategori&id

url

> /contents/responses?kategori=[kategorivalue](#)&id=[idvalue](#)

contoh

/contents/responses?kategori=komentar&id=636ad751-cfa0-11e5-9baf-00269e3e

hasil

```
{

    "status": "error",
    "detail": 

[

        {
            "id": "636ad751-cfa0-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "konten": "TKJ",
            "tipe_respon": "komentar",
            "username": "lasdlashj",
            "tgl_respon": "2016-02-01T17:00:00.000Z",
            "isi": "uuaa"
        }
    ]

}
```
---

# GET?kategori&id&konten

url

> /contents/responses?kategori=[kategorivalue](#)&id=[idvalue](#)&konten=[kontenvalue](#)

contoh

/contents/responses?kategori=komentar&konten=4986e652-ce86-11e5-9fa8-00269e3e&id=636ad751-cfa0-11e5-9baf-00269e3e

hasil

```
{

    "status": "error",
    "detail": 

[

        {
            "id": "636ad751-cfa0-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "konten": "TKJ",
            "tipe_respon": "komentar",
            "username": "lasdlashj",
            "tgl_respon": "2016-02-01T17:00:00.000Z",
            "isi": "uuaa"
        }
    ]

}
```