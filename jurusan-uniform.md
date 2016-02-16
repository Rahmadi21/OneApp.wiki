# JURUSAN - UNIFORM

---
yaitu berisi info seragam yang dimiliki masing masing jurusan

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET      		|get all rows from tbl_seragam	 		  				| 
|GET?id      	|get rows from tbl_seragam with specific id 			| 
|GET?kategori   |get rows from tbl_seragam with specific kategori 	 	| 
|GET?jurusan    |get rows from tbl_seragam with specific jurusan 	 	| 
|POST 			|post data to tbl_seragam		    				 	| 
|PUT 			|update rows from tbl_seragam							|
|DELETE			|delete rows from tbl_seragam							|

---

## GET

url

> /contents/cat_content/jurusan/uniforms

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "b90e2333-ae72-4ebb-aefb-4f3f8f87",
    "kategori": "wearpack",
    "jurusan": "RPL",
    "nama": "pramuka",
    "waktu_pakai": "tiap ari",
    "foto": "kk.jpg"

},

        {
            "id": "f6e0c386-cfdf-11e5-9baf-00269e3e",
            "kategori": "wearpack",
            "jurusan": "RPL",
            "nama": "bit",
            "waktu_pakai": "tiap ari",
            "foto": "asdasdas"
        }
    ]

}
```

---

## GET?ID

url

> /contents/cat_content/jurusan/uniforms?id=[idvalue](#)

contoh

/contents/cat_content/jurusan/uniforms?id=b90e2333-ae72-4ebb-aefb-4f3f8f87

hasil
```

```
{

    "status": "success",
    "detail": 

[

        {
            "id": "b90e2333-ae72-4ebb-aefb-4f3f8f87",
            "kategori": "wearpack",
            "jurusan": "RPL",
            "nama": "pramuka",
            "waktu_pakai": "tiap ari",
            "foto": "kk.jpg"
        }
    ]

}
---

## GET?kategori

url

> /contents/cat_content/jurusan/uniforms?kategori=[kategorivalue](#)

contoh

/contents/cat_content/jurusan/uniforms?kategori=wearpack

hasil
```
{

    "status": "success",
    "detail": 

[

{

    "id": "b90e2333-ae72-4ebb-aefb-4f3f8f87",
    "kategori": "wearpack",
    "jurusan": "RPL",
    "nama": "pramuka",
    "waktu_pakai": "tiap ari",
    "foto": "kk.jpg"

},

        {
            "id": "f6e0c386-cfdf-11e5-9baf-00269e3e",
            "kategori": "wearpack",
            "jurusan": "RPL",
            "nama": "bit",
            "waktu_pakai": "tiap ari",
            "foto": "asdasdas"
        }
    ]

}
```

---

## GET?jurusan

url

> /contents/cat_content/jurusan/uniforms?jurusan=[jurusanvalue](#)

contoh

/contents/cat_content/jurusan/uniforms?jurusan=rpl

hasil
```
{

    "status": "success",
    "detail": 

[

{

    "id": "b90e2333-ae72-4ebb-aefb-4f3f8f87",
    "kategori": "wearpack",
    "jurusan": "RPL",
    "nama": "pramuka",
    "waktu_pakai": "tiap ari",
    "foto": "kk.jpg"

},

        {
            "id": "f6e0c386-cfdf-11e5-9baf-00269e3e",
            "kategori": "wearpack",
            "jurusan": "RPL",
            "nama": "bit",
            "waktu_pakai": "tiap ari",
            "foto": "asdasdas"
        }
    ]

}
```
