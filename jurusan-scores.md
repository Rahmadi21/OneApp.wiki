# JURUSAN SCORE

---
yaitu berisi nilai nem dari setiap jurusan

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET      			|get all rows from tbl_nem	 		  				  | 
|GET?id      		|get rows from tbl_nem with specific id 		  	  | 
|GET?tahun	    	|get rows from tbl_nem with specific tahun	 	 	  | 
|GET?jurusan    	|get rows from tbl_nem with specific jurusan 	 	  |
|GET?tahun&jurusan  |get rows from tbl_nem with specific tahun and jurusan| 
|POST 				|post data to tbl_nem		    				 	  | 
|PUT 				|update rows from tbl_nem						      |
|DELETE				|delete rows from tbl_nem							  |

---

## GET 

url

> /contents/cat_content/jurusan/scores

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "7a398936-d0b4-11e5-b24a-00269e3e",
    "jurusan": "TKJ",
    "tahun": ​2014,
    "nem_tinggi": ​38.88,
    "nem_rendah": ​27

},
{

    "id": "aa721218-cfe6-11e5-9baf-00269e3e",
    "jurusan": "TKJ",
    "tahun": ​2015,
    "nem_tinggi": ​37.25,
    "nem_rendah": ​32.25

},

        {
            "id": "bea86bce-d09b-11e5-b24a-00269e3e",
            "jurusan": "RPL",
            "tahun": ​2014,
            "nem_tinggi": ​39.9,
            "nem_rendah": ​32.4
        }
    ]

}
```

---

## GET?id

url

> /contents/cat_content/jurusan/scores?id=[idvalue](#)

contoh

/contents/cat_content/jurusan/scores?id=7a398936-d0b4-11e5-b24a-00269e3e

hasil

```
{

    "status": "success",
    "detail": 

[

        {
            "id": "7a398936-d0b4-11e5-b24a-00269e3e",
            "jurusan": "TKJ",
            "tahun": ​2014,
            "nem_tinggi": ​38.88,
            "nem_rendah": ​27
        }
    ]

}
```

---

## GET?TAHUN

url

> /contents/cat_content/jurusan/scores?tahun=[tahunvalue](#)

contoh

/contents/cat_content/jurusan/scores?tahun=2015

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "7a398936-d0b4-11e5-b24a-00269e3e",
    "jurusan": "TKJ",
    "tahun": ​2014,
    "nem_tinggi": ​38.88,
    "nem_rendah": ​27

},

        {
            "id": "bea86bce-d09b-11e5-b24a-00269e3e",
            "jurusan": "RPL",
            "tahun": ​2014,
            "nem_tinggi": ​39.9,
            "nem_rendah": ​32.4
        }
    ]

}
```

---

## GET?jurusan

url

> /contents/cat_content/jurusan/scores?jurusan=[jurusanvalue](#)

contoh

/contents/cat_content/jurusan/scores?jurusan=rpl

hasil

```
{

    "status": "success",
    "detail": 

[

        {
            "id": "bea86bce-d09b-11e5-b24a-00269e3e",
            "jurusan": "RPL",
            "tahun": ​2014,
            "nem_tinggi": ​39.9,
            "nem_rendah": ​32.4
        }
    ]

}
```

--- 

## GET?tahun&jurusan

url

> /contents/cat_content/jurusan/scores?jurusan=[jurusanvalue](#)&tahun=[tahunvalue](#)

contoh

/contents/cat_content/jurusan/scores?jurusan=tkj&tahun=2015

hasil

```
{

    "status": "success",
    "detail": 

[

        {
            "id": "aa721218-cfe6-11e5-9baf-00269e3e",
            "jurusan": "TKJ",
            "tahun": ​2015,
            "nem_tinggi": ​37.25,
            "nem_rendah": ​32.25
        }
    ]

}
```