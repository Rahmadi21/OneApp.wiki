# CAT_CONTENT

---

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 
|GET      		|get all rows from tbl_kat_konten	 			  	| 
|POST 			|post data to tbl_kat_konten    				 	| 
|PUT 			|update rows from tbl_kat_konten					|
|DELETE			|delete rows from tbl_kat_konten					|

---

## GET

url

> /contents/cat_content

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "e8006ec6-cbbf-11e5-86b1-00269e3e",
    "konten": "berita"

},
{

    "id": "f1689864-cf1d-11e5-8978-b888e391",
    "konten": "ekskul"

},
{

    "id": "f1678bf8-cf1d-11e5-8978-b888e391",
    "konten": "event"

},
{

    "id": "1523db78-cbc3-11e5-86b1-00269e3e",
    "konten": "jabatan"

},
{

    "id": "6a1ec81d-cbbd-11e5-86b1-00269e3e",
    "konten": "jurusan"

},
{

    "id": "7d740831-cfea-11e5-9baf-00269e3e",
    "konten": "koalisi"

},

        {
            "id": "fe4daf81-cf1d-11e5-8978-b888e391",
            "konten": "prestasi"
        }
    ]

}
```