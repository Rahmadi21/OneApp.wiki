#  PRESTASI KETERANGAN

---
berisi keterangan dari konten prestasi

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 
|GET            |get all rows from tbl_prestasi                   | 
|POST           |post data to tbl_prestasi                        | 
|PUT            |update rows from tbl_prestasi                    |
|DELETE         |delete rows from tbl_prestasi                    |

---

## GET

url
>/contents/cat_content/prestasi

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "59f5990e-d3a2-11e5-8c52-00269e3e",
            "id_kat_konten": "fe4daf81-cf1d-11e5-8978-b888e391",
            "id_user": "1a0448c1-cfe8-11e5-9baf-00269e3e",
            "tgl_posting": "2016-02-16T17:00:00.000Z",
            "judul": "juara 1 paskibra",
            "isi": "yyeeee menang",
            "status": ​1,
            "konten": "prestasi",
            "penulis": "NoMercy"
        }
    ]

}
```