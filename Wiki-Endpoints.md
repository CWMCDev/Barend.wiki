Barend has several endpoints mostly for parsing the leerlingen.candea.nl website and for parsing the zportal api.

# zPortal
Key | Variable
--- | --- | ---
**Title** | Set Token
**URL** | /zportal/settoken/:key
**Method** | POST
**URL Params** | **Required** `id: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `{ "token": "46q...asb014c7mo3kv" }`
**Error Response** | **Example**: <br> _Code_: 403 <br> _Content_: `{"error":"Deze code is niet correct"}`