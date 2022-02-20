ใช้สำหรับค้นหาข้อมูลสินค้า
### Request URL
http://localhost/products/search[?keyword][&title][&mpn][&category][&brand][&page][&size]

### Request parameters
***
|Field|Param Type|Data Type|Description|
|---|---|---|---|
|Authorization       |header  |string   |Basic Authorization |
|api_key (optional)  |header  |string   |You can include your api key in the request or in the header.|
|keyword             |query   |string   |A search keyword phrase is required in addition to one of the identifiers below.|
|title (optional)    |query   |string   |The title of the product(s).|
|mpn (optional)      |query   |string   |The MPN (manufacturers part number) of the product(s). a unique number that is issued by manufacturers to identify individual products|
|category (optional) |query   |string   |The category of the product(s).|
|brand (optional)    |query   |string   |The Brand of the product(s).|
|page                |query   |number   |The page of product(s).|
|size                |query   |number   |Number of product of one page.|


### Response parameters
***
* totalItems number    
* totalPages number    
* currentPage number    
* products    List [...]