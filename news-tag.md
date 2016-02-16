# NEWS TAGS

---
berisi tags yang ada pada konten

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET      		|get all rows from tbl_konten_tag			 			  	|
|GET?id     	|get all rows from tbl_konten_tag			 			  	| 
|GET?konten   	|get all rows from tbl_konten_tag			 			  	|   
|POST 			|post data to tbl_konten_tag		    				 	| 
|PUT 			|update rows from tbl_konten_tag							|
|DELETE			|delete rows from tbl_konten_tag							|

---

# GET

url

>/contents/cat_content/berita/tags

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "4b8fcbb0-d0ae-11e5-b24a-00269e3e",
            "id_konten": "3a568932-d0ae-11e5-b24a-00269e3e",
            "konten": "berita kepada kawan",
            "tag": "hai"
        }
    ]

}
```
---

# GET?ID

url

>/contents/cat_content/berita/tags?id=[idvalue](#)

contoh
/contents/cat_content/berita/tags?id=[idvalue](#)


hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "4b8fcbb0-d0ae-11e5-b24a-00269e3e",
            "id_konten": "3a568932-d0ae-11e5-b24a-00269e3e",
            "konten": "berita kepada kawan",
            "tag": "hai"
        }
    ]

}
```
---

# GET?konten

url

>/contents/cat_content/berita/tags?konten=[kontenvalue](#)

contoh
/contents/cat_content/berita/tags?konten=[kontenvalue](#)


hasil
```

```
---