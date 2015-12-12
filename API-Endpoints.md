Barend has several endpoints mostly for parsing the leerlingen.candea.nl website and for parsing the zportal api.

# zPortal
Key | Variable
--- | --- 
**Title** | Set Token
**URL** | /zportal/settoken/:key
**Method** | GET
**URL Params** | **Required** <br> `key: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `{ "token": "46q...asb014c7mo3kv" }`
**Error Response** | **Example**: <br> _Code_: 403 <br> _Content_: `{"error":"Deze code is niet correct"}`

Key | Variable
--- | --- 
**Title** | Get schedule
**URL** | /zportal/schedule/:week
**Method** | GET
**URL Params** | **Required** <br> `week: Int`
**Success Response** | **Example**: (If Student is logged in on student portal) <br> _Code_: 200 <br> _Content_: ```[ { "id": 162871, "start": 1448866800, "end": 1448869500, "subjects": [ "wi" ], "teachers": [ "pfs" ], "groups": [ "k3b" ], "locations": [ "p151" ], "type": "lesson", "remark": "", "valid": true, "cancelled": false, "modified": false, "moved": false, "changeDescription": "", "startTimeSlot": 1, "endTimeSlot": 1, "branch": "candea", "branchOfSchool": null, "created": 1448375540, "lastModified": 1448375540, "hidden": false, "appointmentInstance": 53058, "new": false, "dayOfWeek": "Maandag", "status": "aanw" }]``` <br>**Example**: (If Student is not logged in on student portal) <br> _Code_: 200 <br> _Content_: ```[ { "id": 162871, "start": 1448866800, "end": 1448869500, "subjects": [ "wi" ], "teachers": [ "pfs" ], "groups": [ "k3b" ], "locations": [ "p151" ], "type": "lesson", "remark": "", "valid": true, "cancelled": false, "modified": false, "moved": false, "changeDescription": "", "startTimeSlot": 1, "endTimeSlot": 1, "branch": "candea", "branchOfSchool": null, "created": 1448375540, "lastModified": 1448375540, "hidden": false, "appointmentInstance": 53058, "new": false }]```
**Error Response** | **Example**: <br> _Code_: 403 <br> _Content_: `{"error":"The used code is invalid"}`

# Student Portal

Key | Variable
--- | --- 
**Title** | Login
**URL** | /portal/students/login/:user/:pass
**Method** | GET
**URL Params** | **Required** <br> `user: String Prefixing "CC"` _OR_ `user: Int`<br> `pass: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `Login Succesfull`
**Error Response** | **Example**: <br> _Code_: 401 <br> _Content_: `{"error":"Wrong Password or Username!"}`<br> 

Key | Variable
--- | --- 
**Title** | Get Presention
**URL** | /portal/students/logout
**Method** | GET
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `Logout Succesfull`

Key | Variable
--- | --- 
**Title** | Get Grades
**URL** | /portal/students/grades
**Method** | GET
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `{"periode":1,"classes":[{"line":0,"title":"Nederlandse taal en literatuur","text":"NETL","grades":["9.4","8.4","6.8"]}]}`
**Error Response** | **Example**: <br> _Code_: 401 <br> _Content_: `{"error":"Please login first"}`

Key | Variable
--- | --- 
**Title** | Get Presention
**URL** | /portal/students/presention
**Method** | GET
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: ` "presentie": [ { "week": "31", "dagen": { "Maandag": [ { "hour": 1, "status": "" }]}}]`
**Error Response** | **Example**: <br> _Code_: 401 <br> _Content_: `{"error":"Please login first"}`

Key | Variable
--- | --- 
**Title** | Get Presention
**URL** | /portal/students/classlist
**Method** | GET
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `{ "classList": [ { "name": " Indy van der Berg ", "id": "112005" }]}`
**Error Response** | **Example**: <br> _Code_: 401 <br> _Content_: `{"error":"Please login first"}`