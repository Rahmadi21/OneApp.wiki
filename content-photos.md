# CONTENT PHOTO

---

digunakan untuk mengambil photo untuk konten

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET      		|get all rows from tbl_foto			 			  	| 
|GET?id      	|get rows from tbl_foto	with specific id 		  	| 
|GET?konten     |get rows from tbl_foto with specific content 	 	| 
|POST 			|post data to tbl_foto		    				 	| 
|PUT 			|update rows from tbl_foto							|
|DELETE			|delete rows from tbl_foto							|

---

# GET 

url

> /contents/photos

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "04d1c991-cfe7-11e5-9baf-00269e3e",
    "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
    "foto": "huhuhu.jpg"

},
{

    "id": "1b151bb5-53e0-4812-a1ef-36575339",
    "id_konten": "2f94ceac-cfe7-11e5-9baf-00269e3e",
    "foto": "hihihi.jpg"

},

        {
            "id": "364200f5-f697-4138-9c94-f92cf092",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "foto": "hihihi.jpg"
        }
    ]

}
```

---

## GET?id

url

> contents/photos?id=[idvalue](#)

contoh

contents/photos?id=04d1c991-cfe7-11e5-9baf-00269e3e

hasil

```
{

    "status": "success",
    "detail": 

[

        {
            "id": "04d1c991-cfe7-11e5-9baf-00269e3e",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "foto": "huhuhu.jpg"
        }
    ]

}
```

---

## GET?KONTEN

url

> contents/photos?konten=[idkontenvalue](#)

contoh

contents/photos?konten=4986e652-ce86-11e5-9fa8-00269e3e

hasil

```
{

    "status": "success",
    "detail": 

[

{

    "id": "04d1c991-cfe7-11e5-9baf-00269e3e",
    "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
    "foto": "huhuhu.jpg"

},

        {
            "id": "364200f5-f697-4138-9c94-f92cf092",
            "id_konten": "4986e652-ce86-11e5-9fa8-00269e3e",
            "foto": "hihihi.jpg"
        }
    ]

}
```