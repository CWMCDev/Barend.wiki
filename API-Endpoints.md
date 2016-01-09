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
**URL** | /zportal/schedule/:type/:id/:week/:token
**Method** | GET
**URL Params** | **Required** <br> `type: String - must be one of following: student, teacher, room, class, subject` <br> `id: String - must be a matching one to type` <br> `week: Int` <br> `token: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: ```[ { "id": 162871, "start": 1448866800, "end": 1448869500, "subjects": [ "wi" ], "teachers": [ "pfs" ], "groups": [ "k3b" ], "locations": [ "p151" ], "type": "lesson", "remark": "", "valid": true, "cancelled": false, "modified": false, "moved": false, "changeDescription": "", "startTimeSlot": 1, "endTimeSlot": 1, "branch": "candea", "branchOfSchool": null, "created": 1448375540, "lastModified": 1448375540, "hidden": false, "appointmentInstance": 53058, "new": false }]```
**Error Response** | **Example**: <br> _Code_: 403 <br> _Content_: `{"error":"The used code is invalid"}`

Key | Variable
--- | --- 
**Title** | Get schedule
**URL** | /zportal/schedule/:week/:token/:user/:userToken
**Method** | GET
**URL Params** | **Required** <br> `week: Int` <br> `token: String` <br> `user: String Prefixing "CC"` <br> `userToken: String - Token you get from portal auth`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: ```[ { "id": 162871, "start": 1448866800, "end": 1448869500, "subjects": [ "wi" ], "teachers": [ "pfs" ], "groups": [ "k3b" ], "locations": [ "p151" ], "type": "lesson", "remark": "", "valid": true, "cancelled": false, "modified": false, "moved": false, "changeDescription": "", "startTimeSlot": 1, "endTimeSlot": 1, "branch": "candea", "branchOfSchool": null, "created": 1448375540, "lastModified": 1448375540, "hidden": false, "appointmentInstance": 53058, "new": false, "dayOfWeek": "Maandag", "status": "aanw" }]```
**Error Response** | **Example**: <br> _Code_: 403 <br> _Content_: `{"error":"The used code is invalid"}`

# Student Portal
Key | Variable
--- | --- 
**Title** | Register
**URL** | /auth/register/:user/:password
**Method** | GET
**URL Params** | **Required** <br> `user: String Prefixing "CC"` <br> `password: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `{ "token": "4DPTqkSNIPdvBZId2gwC3UFeJ8M" }`

Key | Variable
--- | --- 
**Title** | Get Grades
**URL** | /portal/students/grades/:period/:user/:token
**Method** | GET
**URL Params** | **Required** <br> 'period: Int'<br> `user: String Prefixing "CC"` <br> `token: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `{"periode":1,"classes":[{"line":0,"title":"Nederlandse taal en literatuur","text":"NETL","grades":["9.4","8.4","6.8"]}]}`

Key | Variable
--- | --- 
**Title** | Get Presention
**URL** | /portal/students/presention/:user/:token
**Method** | GET
**URL Params** | **Required** <br> `user: String Prefixing "CC"` <br> `token: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: ` "presentie": [ { "week": "31", "dagen": { "Maandag": [ { "hour": 1, "status": "" }]}}]`

Key | Variable
--- | --- 
**Title** | Get Class list
**URL** | /portal/students/classlist/:user/:token
**Method** | GET
**URL Params** | **Required** <br> `user: String Prefixing "CC"` <br> `token: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `{ "classList": [ { "name": " Indy van der Berg ", "id": "112005" }]}`

Key | Variable
--- | --- 
**Title** | Get Profile
**URL** | /portal/students/profile/:user/:token
**Method** | GET
**URL Params** | **Required** <br> `user: String Prefixing "CC"` <br> `token: String`
**Success Response** | **Example**: <br> _Code_: 200 <br> _Content_: `{ "student": { "name": " Chris Witteveen ", "studentnumber": "111748", "class": "V6E", "birthdate": "28-04-1998", "phonenumbers": { "home": " 026-3117020 ", "mobile": " " } }, "adress": { "street": "Heilweg 36", "zipcode": "6932KJ", "place": "WESTERVOORT" }, "mentor": { "name": " A. Steenbergen ", "abbreviation": "Stn", "email": "a.steenbergen@candea.nl" }, "Profile": { "profile": "Atheneum NT-NG", "code": "0174", "abbreviation": "ATH-NTNG", "year": "4 5 6" } }