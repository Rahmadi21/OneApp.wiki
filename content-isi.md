# CONTENT ISI

---

digunakan untuk menampilkan isi konten seperti berita, jurusan, event dan lainnya

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 
|GET:cat      	|get rows from tbl_konten with specific content tipe use kategori as parameter| 
|GET:cat?id 	|get rows from tbl_konten with specific content and specific id | 
|POST 			|post data to tbl_konten    				 	| 
|PUT 			|update rows from tbl_konten					|
|DELETE			|delete rows from tbl_konten					|

---

## GET:cat

url

> /contents/cat_content/[kategorivalue](#)

contoh
/contents/cat_content/jurusan


atau 


/contents/cat_content/berita

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "41a2d796-d092-11e5-b24a-00269e3e",
    "id_kat_konten": "6a1ec81d-cbbd-11e5-86b1-00269e3e",
    "id_user": "735d6e15-ce7b-11e5-9fa8-00269e3e",
    "tgl_posting": "2016-02-10T17:00:00.000Z",
    "judul": "RPL",
    "isi": "juhuhu",
    "status": ​1,
    "konten": "jurusan",
    "penulis": "lasdlashj"

},
{

    "id": "452dd11b-d3be-11e5-8c52-00269e3e",
    "id_kat_konten": "6a1ec81d-cbbd-11e5-86b1-00269e3e",
    "id_user": "1a0448c1-cfe8-11e5-9baf-00269e3e",
    "tgl_posting": "2016-02-08T17:00:00.000Z",
    "judul": "MM",
    "isi": "naskdjasfdjasfdla",
    "status": ​1,
    "konten": "jurusan",
    "penulis": "NoMercy"

},
{
    "id": "4986e652-ce86-11e5-9fa8-00269e3e",
    "id_kat_konten": "6a1ec81d-cbbd-11e5-86b1-00269e3e",
    "id_user": "735d6e15-ce7b-11e5-9fa8-00269e3e",
    "tgl_posting": "2016-02-08T17:00:00.000Z",
    "judul": "TKJ",
    "isi": "open your eyes look up to the sky and see....., im just a poor boy i need no simphaty. because im easy come easy go little high little low. anyway the wind blow doesnt really matter to me. to mee",
    "status": ​1,
   "konten": "jurusan",
   "penulis": "lasdlashj"
}
    ]

}
```

---

## GET:CAT?ID

url

> contents/cat_content/[kategorivalue](#)?id=[idvalue](#)

contoh

contents/cat_content/jurusan?id=41a2d796-d092-11e5-b24a-00269e3e

hasil

```
{

    "status": "success",
    "detail": 

[

        {
            "id": "41a2d796-d092-11e5-b24a-00269e3e",
            "id_kat_konten": "6a1ec81d-cbbd-11e5-86b1-00269e3e",
            "id_user": "735d6e15-ce7b-11e5-9fa8-00269e3e",
            "tgl_posting": "2016-02-10T17:00:00.000Z",
            "judul": "RPL",
            "isi": "juhuhu",
            "status": ​1,
            "konten": "jurusan",
            "penulis": "lasdlashj"
        }
    ]

}
```