Search Product เป็น API สำหรับค้นหาข้อมูลสินค้า
### Request URL
http://localhost/products/search[?keyword][&title][&mpn][&category][&brand][&api_key]

### Request parameters
***
* keyword                  string    A search keyword phrase is required in addition to one of the identifiers below.
* title (optional)         string    The title of the product(s).
* mpn (optional)           string    The MPN (manufacturers part number) of the product(s).
* category (optional)      string    The category of the product(s).
* brand (optional)         string    The Brand of the product(s).
* api_key (optional)       string    You can include your api key in the request or in the header.
* page                     number    The page of product(s).
* size                     number    Number of product of one page.


### Response parameters
***
* totalItems number    
* totalPages number    
* currentPage number    
* products    List [...]




## Request
{
"keyword": "NMD",

}
## Response

{
"success": true,
"status": 200,
"item": [{

},{}]
}