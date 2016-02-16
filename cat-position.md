# CAT POSITION

---
yaitu berisi kategori jabatan yang ada pada sekolah

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET      		|get all rows from tbl_kat_jabatan			 			  	|  
|POST 			|post data to tbl_kat_jabatan		    				 	| 
|PUT 			|update rows from tbl_kat_jabatan							|
|DELETE			|delete rows from tbl_kat_jabatan							|

---

# GET

url

> contents/cat_position

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "10519e66-cbc1-11e5-86b1-00269e3e",
    "jabatan": "kepala program"

},
{

    "id": "199076f9-cf1e-11e5-8978-b888e391",
    "jabatan": "Hubungan Industri"

},
{

    "id": "1990c698-cf1e-11e5-8978-b888e391",
    "jabatan": "guru"

},
{

    "id": "39460011-cf20-11e5-8978-b888e391",
    "jabatan": "wakil kepala sekolah"

},

        {
            "id": "d091d588-cbc0-11e5-86b1-00269e3e",
            "jabatan": "kepala sekolah"
        }
    ]

}
```