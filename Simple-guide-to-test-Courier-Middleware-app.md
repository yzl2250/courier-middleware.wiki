1. Login docker.
2. Run docker command "docker run -d -p 8088:8088 yzl2250/courier-middleware-docker".
3. Open postman.
4. Select POST and input this into the URL (http://localhost:8088/GetCourierRate).
5. Under Body (raw), input the JSON request.

{  
    "fromPostalCode" : "41000",  
    "toPostalCode" : "84000",  
    "goodsType" : "document",  
    "weight" : 1,  
    "length" : 12,  
    "height" : 14,  
    "width" : 5,  
    "originCountry" : "MY",  
    "originState" : "Selangor",  
    "destinationCountry" : "MY",  
    "destinationState" : "Johor",  
    "insured" : true,  
    "insuranceValue" : 4000  
}  



fromPostalCode - String - Mandatory  
toPostalCode - String - Mandatory  
goodsType - String - Mandatory (parcel/document/all*)  all is only workable on certain courier  
weight - Number - Mandatory  
length - Number - Mandatory  
height - Number - Mandatory  
width - Number - Mandatory  
originCountry - String - Mandatory (Country Code)  
originState - String - Mandatory  
destinationCountry - String - Mandatory (Country Code)  
destinationState - String - Mandatory  
insured - Boolean - Optional  
insuranceValue - Number - Optional  


