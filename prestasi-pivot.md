# PRESTASI PIVOT

---

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET    	  		|get all rows from tbl_prestasi_pivot					|
|GET?id      		|get rows from tbl_prestasi_pivot with specific id 		|
|GET?konten      	|get rows from tbl_prestasi_pivot with specific konten  |
|GET?peserta      	|get rows from tbl_prestasi_pivot with specific peserta |

---
## GET

url

>/contents/cat_content/prestasi/prestasi_pivot

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "78bd1f0a-d3a2-11e5-8c52-00269e3e",
            "id_konten": "59f5990e-d3a2-11e5-8c52-00269e3e",
            "id_prestasi": "6b85c121-d3a2-11e5-8c52-00269e3e"
        }
    ]

}
```
---

## GET?id

url

>/contents/cat_content/prestasi/prestasi_pivot?id=[idvalue](#)

contoh

/contents/cat_content/prestasi/prestasi_pivot?id=78bd1f0a-d3a2-11e5-8c52-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "78bd1f0a-d3a2-11e5-8c52-00269e3e",
            "id_konten": "59f5990e-d3a2-11e5-8c52-00269e3e",
            "id_prestasi": "6b85c121-d3a2-11e5-8c52-00269e3e"
        }
    ]

}
```
---

## GET?konten

url

>/contents/cat_content/prestasi/prestasi_pivot?konten=[kontenvalue](#)

contoh

/contents/cat_content/prestasi/prestasi_pivot?konten=59f5990e-d3a2-11e5-8c52-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "78bd1f0a-d3a2-11e5-8c52-00269e3e",
            "id_konten": "59f5990e-d3a2-11e5-8c52-00269e3e",
            "id_prestasi": "6b85c121-d3a2-11e5-8c52-00269e3e"
        }
    ]

}
```
---
## GET?peserta

url

>/contents/cat_content/prestasi/prestasi_pivot?peserta=[pesertavalue](#)

contoh

/contents/cat_content/prestasi/prestasi_pivot?peserta=6b85c121-d3a2-11e5-8c52-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "78bd1f0a-d3a2-11e5-8c52-00269e3e",
            "id_konten": "59f5990e-d3a2-11e5-8c52-00269e3e",
            "id_prestasi": "6b85c121-d3a2-11e5-8c52-00269e3e"
        }
    ]

}
```
---