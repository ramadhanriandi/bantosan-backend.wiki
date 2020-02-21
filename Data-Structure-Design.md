### ADMIN
- adminId : int
- username : string
- email : string
- password : string
- createdBy : string
- updatedBy : string
- createdDate : datetime
- updatedDate : datetime

### USER
- userId : int
- username : string
- email : string
- password : string
- phone : string
- address : string
- avatar : file
- identityNumber : string
- identityName : string
- identityFile : file
- isVerified : bool
- createdBy : string
- updatedBy : string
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
- reporter : int
- createdBy : string
- updatedBy : string
- createdDate : datetime
- updatedDate : datetime

### FUNDING
- fundingId : int
- name : string
- description : text
- disaster : int
- publisher : int
- target : bigDecimal
- day : int
- image : file
- accountNumber : string
- accountHolder : string
- bank : string
- isVerified: bool
- createdBy : string
- updatedBy : string
- createdDate : datetime
- updatedDate : datetime

### DONATION
- donationId : int
- funding : int
- donatur : int
- account : int
- nominal : bigDecimal
- anonymous : bool
- invoice : file
- isVerified : bool
- createdBy : string
- updatedBy : string
- createdDate : datetime
- updatedDate : datetime

### PAYMENT ACCOUNT
- accountId : int
- accountNumber : string
- accountHolder : string
- bankName : string
- bankLogo : file
- createdBy : string
- updatedBy : string
- createdDate : datetime
- updatedDate : datetime