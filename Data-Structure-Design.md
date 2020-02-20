DISASTER
- id : int
- name : string
- description : text
- city : string
- location : coordinates
- category : string
- status : string
- image : file
- reporter : int
- createdAt : datetime

USER
- id : int
- name : string
- email : string
- password : string
- ktp : string
- phone : string
- address : string
- verified : bool
- image : file

FUNDING
- id : int
- name : string
- description : text
- target : bigDecimal
- day : int
- address : string
- image : file
- disaster : int
- publisher : int
- createdAt : datetime

DONATION
- id : int
- funding : int
- donor : int 
- nominal : bigDecimal
- anonymous : bool
- createdAt : datetime