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
**URL** | /zportal/schedule/:week/:token/:user/:pass
**Method** | GET
**URL Params** | **Required** <br> `token: String`<br> `week: Int` `user: String Prefixing "CC"` _OR_ `user: Int`<br> `pass: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: ```[ { "id": 132229, "start": 1448264700, "end": 1448267400, "subjects": [ "schk" ], "teachers": [ "stn" ], "groups": [ "v6.schk1" ], "locations": [ "s206" ], "type": "lesson", "remark": "", "valid": true, "cancelled": false, "modified": false, "moved": false, "changeDescription": "", "startTimeSlot": 2, "endTimeSlot": 2, "branch": "candea", "branchOfSchool": null, "created": 1447403308, "lastModified": 1447403308, "hidden": false, "appointmentInstance": 36561, "new": false }]```
**Error Response** | **Example**: <br> _Code_: 403 <br> _Content_: `{"error":"The token is incorrect"}`

# Leerlingen Portal

Key | Variable
--- | --- 
**Title** | Get Grades
**URL** | /portal/students/grades/:user/:pass
**Method** | GET
**URL Params** | **Required** <br> `user: String Prefixing "CC"` _OR_ `user: Int`<br> `pass: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `{"periode":1,"classes":[{"line":0,"title":"Nederlandse taal en literatuur","text":"NETL","grades":["9.4","8.4","6.8"]}]}`
**Error Response** | **Example**: <br> _Code_: 401 <br> _Content_: `Wrong Password or Username!`<br>_Or_<br>_Code_: 401 <br> _Content_: `Please set username and password first`

Key | Variable
--- | --- 
**Title** | Get Presention
**URL** | /portal/students/presention/:user/:pass
**Method** | GET
**URL Params** | **Required** <br> `user: String Prefixing "CC"` _OR_ `user: Int`<br> `pass: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `{"presentie":[{"week":"31","dagen":{"Maandag":[{"uur":1,"status":" "}]}}]}`
**Error Response** | **Example**: <br> _Code_: 401 <br> _Content_: `Wrong Password or Username!`<br>_Or_<br>_Code_: 401 <br> _Content_: `Please set username and password first`