# JURUSAN - COURSES

---
yaitu berisi mata pelajaran dari setiap jurusan

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET      		|get all rows from tbl_nama_pelajaran	 		  				| 
|GET?id      	|get rows from tbl_nama_pelajaran with specific id 			  	| 
|GET?kategori   |get rows from tbl_nama_pelajaran with specific kategori 	 	| 
|GET?jurusan    |get rows from tbl_nama_pelajaran with specific jurusan 	 	| 
|POST 			|post data to tbl_nama_pelajaran		    				 	| 
|PUT 			|update rows from tbl_nama_pelajaran							|
|DELETE			|delete rows from tbl_nama_pelajaran							|

---

## GET

url

> /contents/cat_content/jurusan/courses

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "923f9b52-d098-11e5-b24a-00269e3e",
    "id_konten": "41a2d796-d092-11e5-b24a-00269e3e",
    "id_kategori": "0c31bb51-cbc0-11e5-86b1-00269e3e",
    "nama_pelajaran": "bibibibi",
    "kategori": "produktif",
    "jurusan": "RPL"

},

        {
            "id": "b8c5925a-cfe6-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "id_kategori": "0c31bb51-cbc0-11e5-86b1-00269e3e",
            "nama_pelajaran": "olahraga",
            "kategori": "produktif",
            "jurusan": "TKJ"
        }
    ]

}
```

---
## GET?id

url
> /contents/cat_content/jurusan/courses?id=[idvalue](#)

contoh

/contents/cat_content/jurusan/courses?id=923f9b52-d098-11e5-b24a-00269e3e

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "923f9b52-d098-11e5-b24a-00269e3e",
    "id_konten": "41a2d796-d092-11e5-b24a-00269e3e",
    "id_kategori": "0c31bb51-cbc0-11e5-86b1-00269e3e",
    "nama_pelajaran": "bibibibi",
    "kategori": "produktif",
    "jurusan": "RPL"

},

        {
            "id": "b8c5925a-cfe6-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "id_kategori": "0c31bb51-cbc0-11e5-86b1-00269e3e",
            "nama_pelajaran": "olahraga",
            "kategori": "produktif",
            "jurusan": "TKJ"
        }
    ]

}
```

---

## GET?kategori

url

> /contents/cat_content/jurusan/courses?kategori=[kategorivalue](#)

contoh

/contents/cat_content/jurusan/courses?kategori=produktif

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "923f9b52-d098-11e5-b24a-00269e3e",
    "id_konten": "41a2d796-d092-11e5-b24a-00269e3e",
    "id_kategori": "0c31bb51-cbc0-11e5-86b1-00269e3e",
    "nama_pelajaran": "bibibibi",
    "kategori": "produktif",
    "jurusan": "RPL"

},

        {
            "id": "b8c5925a-cfe6-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "id_kategori": "0c31bb51-cbc0-11e5-86b1-00269e3e",
            "nama_pelajaran": "olahraga",
            "kategori": "produktif",
            "jurusan": "TKJ"
        }
    ]

}
```

## GET?jurusan

url

>/contents/cat_content/jurusan/courses?jurusan=[jurusanvalue](#)

contoh

/contents/cat_content/jurusan/courses?jurusan=rpl

```
{

    "status": "success",
    "detail": 

[

        {
            "id": "923f9b52-d098-11e5-b24a-00269e3e",
            "id_konten": "41a2d796-d092-11e5-b24a-00269e3e",
            "id_kategori": "0c31bb51-cbc0-11e5-86b1-00269e3e",
            "nama_pelajaran": "bibibibi",
            "kategori": "produktif",
            "jurusan": "RPL"
        }
    ]

}
```