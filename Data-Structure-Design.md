### ADMIN
- adminId : int
- name : string
- email : string
- password : string
- createdBy : int
- updatedBy : int
- createdDate : datetime
- updatedDate : datetime

### USER
- userId : int
- name : string
- email : string
- password : string
- phone : string
- address : string
- avatar : file
- identityNumber : string
- identityFile : file
- isVerified : bool
- createdBy : int
- updatedBy : int
- createdDate : datetime
- updatedDate : datetime

### DISASTER
- disasterId : int
- name : string
- description : text
- city : string
- location : coordinates
- category : string
- status : string
- image : file
- isVerified : bool
- createdBy : int
- updatedBy : int
- createdDate : datetime
- updatedDate : datetime

### FUNDING
- fundingId : int
- name : string
- description : text
- city : string
- disaster : int
- target : bigDecimal
- day : int
- image : file
- accountNumber : string
- accountHolder : string
- bankName : string
- isVerified: bool
- createdBy : int
- updatedBy : int
- createdDate : datetime
- updatedDate : datetime

### DONATION
- donationId : int
- funding : int
- account : int
- nominal : bigDecimal
- anonymous : bool
- account : int 
- invoice : file
- isVerified : bool
- createdBy : int
- updatedBy : int
- createdDate : datetime
- updatedDate : datetime

### BANK ACCOUNT
- accountId : int
- accountNumber : string
- accountHolder : string
- bankName : string
- bankLogo : file
- createdBy : int
- updatedBy : int
- createdDate : datetime
- updatedDate : datetime