### USER
- _id: objectId
- username: string
- email: string
- password: string
- fullname: string (null)
- phone: string (null)
- status: string (option: "Unverified", "Rejected", "Pending", "Verified")
- role: string (option: "User", "Admin")
- avatar: objectId-file(null)
- identity: objectId-file (null)
- createdAt: timestamp
- updatedAt: timestamp

***

### DISASTER
- _id: objectId
- name: string
- category: string (option: "Flood", "Earthquake", "Tsunami", "Wildfire", "Landslide", "Volcano")
- status: string (option: "Rejected", "Pending", "Verified")
- description: string
- location: { name: string, map: { type: "Point", coordinates: array of double } }
- evidence: string
- display: string (option: "Show", "Hidden")
- createdAt: timestamp
- updatedAt: timestamp
- isDeleted: boolean
- createdBy: { _id: objectId, username: string }
- updatedBy: objectId

***

### FUNDRAISING
- _id: objectId
- title: string
- description: string
- image: objectId-file
- day: int
- target: double
- status: string (option: "Done", "Rejected", "Pending", "Ongoing")
- startDate: date (null)
- endDate: date (null)
- createdAt: timestamp
- updatedAt: timestamp
- isDeleted: boolean
- createdBy: { _id: objectId, username: string, fullname: string }
- updatedBy: objectId
- banks: [{ bankId: int, name: string, accountNumber: string, accountHolder: string }]
- totalDonation: double
- donationByBank: [{ bankId: int, total: double }]

***

### DONATION
- _id: objectId
- nominal: double
- proof: objectId-file
- status: string (option: "Rejected", "Pending", "Verified")
- createdAt: timestamp
- updatedAt: timestamp
- createdBy: { _id: objectId, username: string }
- updatedBy: objectId
- bank: int
- fundraising: { _id: objectId, title: string }