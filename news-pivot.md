# NEWS PIVOT

---

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET    	  		|get all rows from tbl_konten_pivot|
|GET?id      		|get rows from tbl_konten_pivot with specific id|
|GET?konten      		|get rows from tbl_konten_pivot with specific konten|
|GET?tag      		|get rows from tbl_konten_pivot with specific tag|

---
## GET

url

>/contents/cat_content/berita/pivot

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "606cd4fb-d0ae-11e5-b24a-00269e3e",
            "id_konten": "3a568932-d0ae-11e5-b24a-00269e3e",
            "id_tag": "4b8fcbb0-d0ae-11e5-b24a-00269e3e"
        }
    ]

}
```
---

## GET?id

url

>/contents/cat_content/berita/pivot?id=[idvalue](#)

contoh

/contents/cat_content/berita/pivot?id=606cd4fb-d0ae-11e5-b24a-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "606cd4fb-d0ae-11e5-b24a-00269e3e",
            "id_konten": "3a568932-d0ae-11e5-b24a-00269e3e",
            "id_tag": "4b8fcbb0-d0ae-11e5-b24a-00269e3e"
        }
    ]

}
```
---

## GET?konten

url

>/contents/cat_content/berita/pivot?konten=[kontenvalue](#)

contoh

/contents/cat_content/berita/pivot?konten=3a568932-d0ae-11e5-b24a-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "606cd4fb-d0ae-11e5-b24a-00269e3e",
            "id_konten": "3a568932-d0ae-11e5-b24a-00269e3e",
            "id_tag": "4b8fcbb0-d0ae-11e5-b24a-00269e3e"
        }
    ]

}
```
---
## GET?tag

url

>/contents/cat_content/berita/pivot?tag=[tagvalue](#)

contoh

/contents/cat_content/berita/pivot?tag=4b8fcbb0-d0ae-11e5-b24a-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "606cd4fb-d0ae-11e5-b24a-00269e3e",
            "id_konten": "3a568932-d0ae-11e5-b24a-00269e3e",
            "id_tag": "4b8fcbb0-d0ae-11e5-b24a-00269e3e"
        }
    ]

}
```
---