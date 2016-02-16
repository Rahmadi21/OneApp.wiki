# REPORT

---
berisi daftar user yang direport atas perilaku buruk

| COMMAND       | FUNCTION      | 
| ------------- |:------------- | 	
|GET      		|get all rows from tbl_report			 			  	| 
|GET?id      	|get rows from tbl_report with specific id				| 
|GET?pelapor	|get rows from tbl_report with specific pelapor		  	| 
|GET?terlapor	|get rows from tbl_report with specific terlapor		|  
|POST 			|post data to tbl_report		    				 	| 
|PUT 			|update rows from tbl_report							|
|DELETE			|delete rows from tbl_report							|

---

## GET

url
/reports
>

hasil
```
{

    "status": "success",
    "detail": 

[

{

    "id": "2df1298b-cfc8-11e5-9baf-00269e3e",
    "id_user_pelapor": "735d6e15-ce7b-11e5-9fa8-00269e3e",
    "id_user_terlapor": "735d6e15-ce7b-11e5-9fa8-00269e3e",
    "id_respon": "e040d480-cf9f-11e5-9baf-00269e3e",
    "status": ​0,
    "tgl_report": "2016-02-15T17:00:00.000Z"

},
{

    "id": "2e27c1f1-cfc1-11e5-9baf-00269e3e",
    "id_user_pelapor": "735d6e15-ce7b-11e5-9fa8-00269e3e",
    "id_user_terlapor": "b51a199a-ce86-11e5-9fa8-00269e3e",
    "id_respon": "636ad751-cfa0-11e5-9baf-00269e3e",
    "status": ​0,
    "tgl_report": "2016-02-08T17:00:00.000Z"

},

        {
            "id": "a67c79e4-cfcb-11e5-9baf-00269e3e",
            "id_user_pelapor": "25ddd437-cfcb-11e5-9baf-00269e3e",
            "id_user_terlapor": "52770570-cfcb-11e5-9baf-00269e3e",
            "id_respon": "69fe3581-cfcb-11e5-9baf-00269e3e",
            "status": ​1,
            "tgl_report": "2016-02-09T17:00:00.000Z"
        }
    ]

}
```
---
## GET?id

url

>/reports?id=[idvalue](#)

contoh

/reports?id=2df1298b-cfc8-11e5-9baf-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "2df1298b-cfc8-11e5-9baf-00269e3e",
            "id_user_pelapor": "735d6e15-ce7b-11e5-9fa8-00269e3e",
            "id_user_terlapor": "735d6e15-ce7b-11e5-9fa8-00269e3e",
            "id_respon": "e040d480-cf9f-11e5-9baf-00269e3e",
            "status": ​0,
            "tgl_report": "2016-02-15T17:00:00.000Z"
        }
    ]

}
```
---
## GET?pelapor

url

>/reports?pelapor=[pelaporvalue](#)

contoh

/reports?pelapor=735d6e15-ce7b-11e5-9fa8-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

{

    "id": "2df1298b-cfc8-11e5-9baf-00269e3e",
    "id_user_pelapor": "735d6e15-ce7b-11e5-9fa8-00269e3e",
    "id_user_terlapor": "735d6e15-ce7b-11e5-9fa8-00269e3e",
    "id_respon": "e040d480-cf9f-11e5-9baf-00269e3e",
    "status": ​0,
    "tgl_report": "2016-02-15T17:00:00.000Z"

},

        {
            "id": "2e27c1f1-cfc1-11e5-9baf-00269e3e",
            "id_user_pelapor": "735d6e15-ce7b-11e5-9fa8-00269e3e",
            "id_user_terlapor": "b51a199a-ce86-11e5-9fa8-00269e3e",
            "id_respon": "636ad751-cfa0-11e5-9baf-00269e3e",
            "status": ​0,
            "tgl_report": "2016-02-08T17:00:00.000Z"
        }
    ]

}
```
---
## GET?terlapor

url

>/reports?terlapor=[terlaporvalue](#)

contoh

/reports?terlapor=b51a199a-ce86-11e5-9fa8-00269e3e

hasil
```
{

    "status": "success",
    "detail": 

[

        {
            "id": "2e27c1f1-cfc1-11e5-9baf-00269e3e",
            "id_user_pelapor": "735d6e15-ce7b-11e5-9fa8-00269e3e",
            "id_user_terlapor": "b51a199a-ce86-11e5-9fa8-00269e3e",
            "id_respon": "636ad751-cfa0-11e5-9baf-00269e3e",
            "status": ​0,
            "tgl_report": "2016-02-08T17:00:00.000Z"
        }
    ]

}
```
---