# jabatan - KETERANGAN

---
berisi keterangan dari konten jabatan

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET      		|get all rows from tbl_nama_pelajaran	 		  				| 
|GET?id      	|get rows from tbl_nama_pelajaran with specific id 			  	| 
|GET?jabatan    |get rows from tbl_nama_pelajaran with specific kategori 	 	| 
|GET?jurusan    |get rows from tbl_nama_pelajaran with specific jurusan 	 	| 
|POST 			|post data to tbl_nama_pelajaran		    				 	| 
|PUT 			|update rows from tbl_nama_pelajaran							|
|DELETE			|delete rows from tbl_nama_pelajaran							|

---

## GET

url

>/contents/cat_content/jabatan/ket_jabatan

hasil
```
{

    "status": "success",
    "detail": 

[

{

    "id": "b036f0fb-cfe8-11e5-9baf-00269e3e",
    "id_konten": "2f94ceac-cfe7-11e5-9baf-00269e3e",
    "jabatan": "guru",
    "nama": "i made ",
    "bidang": "kepala sekolah"

},

        {
            "id": "c8cf910f-d092-11e5-b24a-00269e3e",
            "id_konten": "41a2d796-d092-11e5-b24a-00269e3e",
            "jabatan": "guru",
            "nama": "tsabit",
            "bidang": "kepala sekolah"
        }
    ]

}
```
---

## GET?id

url

>/contents/cat_content/jabatan/ket_jabatan?id=[idvalue](#)

contoh

/contents/cat_content/jabatan/ket_jabatan?id=b036f0fb-cfe8-11e5-9baf-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "b036f0fb-cfe8-11e5-9baf-00269e3e",
            "id_konten": "2f94ceac-cfe7-11e5-9baf-00269e3e",
            "jabatan": "guru",
            "nama": "i made ",
            "bidang": "kepala sekolah"
        }
    ]

}
```
---

## GET?jabatan

url

>/contents/cat_content/jabatan/ket_jabatan?jabatan=[jabatanvalue](#)

contoh

/contents/cat_content/jabatan/ket_jabatan?jabatan=guru

hasil
```
{

    "status": "success",
    "detail": 

[

{

    "id": "b036f0fb-cfe8-11e5-9baf-00269e3e",
    "id_konten": "2f94ceac-cfe7-11e5-9baf-00269e3e",
    "jabatan": "guru",
    "nama": "i made ",
    "bidang": "kepala sekolah"

},

        {
            "id": "c8cf910f-d092-11e5-b24a-00269e3e",
            "id_konten": "41a2d796-d092-11e5-b24a-00269e3e",
            "jabatan": "guru",
            "nama": "tsabit",
            "bidang": "kepala sekolah"
        }
    ]

}
```
---

## GET?konten

url

>/contents/cat_content/jabatan/ket_jabatan?konten=[kontenvalue](#)

contoh

/contents/cat_content/jabatan/ket_jabatan?konten=2f94ceac-cfe7-11e5-9baf-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "b036f0fb-cfe8-11e5-9baf-00269e3e",
            "id_konten": "2f94ceac-cfe7-11e5-9baf-00269e3e",
            "jabatan": "guru",
            "nama": "i made ",
            "bidang": "kepala sekolah"
        }
    ]

}
```
---