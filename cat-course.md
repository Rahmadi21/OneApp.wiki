# CAT UNIFORM

---
yaitu berisi kategori pelajaran yang ada pada sekolah

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET      		|get all rows from tbl_kat_pelajaran		 		  	|  
|POST 			|post data to tbl_kat_pelajaran	    				 	| 
|PUT 			|update rows from tbl_kat_pelajaran						|
|DELETE			|delete rows from tbl_kat_pelajaran						|

---

# GET

url

> contents/cat_course

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "054d819a-cbc0-11e5-86b1-00269e3e",
    "nama_kat": "adaptif"

},
{

    "id": "0c31bb51-cbc0-11e5-86b1-00269e3e",
    "nama_kat": "produktif"

},

        {
            "id": "deab2343-cf1d-11e5-8978-b888e391",
            "nama_kat": "normatif"
        }
    ]

}
```