# /student/register

     
      +-------------------------INPUT--------------------------------+
      | ID, phoneno, fatherno, DOB, currentStatus, authkey, password | 
      +--------------------------------------------------------------+
       ↓↓↓↓↓↓↓↓↓↓↓↓↓
      +-------------+    +---------------------+    +------------------------+    +----------------+
      | Check in DB | -> | Validate Given Data | -> | Check ID in College DB | -> | Store it in DB |
      +-------------+    +---------------------+    +------------------------+    +----------------+
                                                                                   ↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓
                                +---------------------------OUTPUT---------------------------------+
                                | return status of registration, name of user registered and error |
                                +------------------------------------------------------------------+
     


This is the url where you need to submit some data to register the student

## Input

Request Type: POST

#### In Header
     password: A password is required, No minimum or maximum length is set
     Content-Type: 'application/x-www-form-urlencoded'
     authkey: An Authentication Key is required along with all the requests as the most basic form of authentication.
     _deviceid: A unique Device ID has to be sent in header, But if the device is being used for the first time then just send null or nothing at all and you'll get a new deviceid for that device. It is an unique 12bytes hash that is used to uniquely identify each device and this deviceid is also associated with Accesstokens. 

#### In Body
    _id: Student ID
    phoneno: Phone number of student
    fatherno: Student's father number
    DOB: Date of Birth in DDMMYYYY format
    currentStatus: Current Status of Student, Can be hostel or dayscholar

## Output
All results are sent as Strings, You need to parse them at in your app to make them usable.

* Success: ```{"registerStatus":'200OK',"error": false,"name":${Student.Name},"_deviceid": deviceID}``` 

In cases when it fails to register successfully

* Error Occurs in saving information to db: ```{"error":true,"errorDesc":"Error occured while saving information to database","registerStatus":'700E',"_deviceid":deviceID}```

* Error Occured in Validation: ```{error:"Invalid "+invalidKEYSSTRING,keys:invalidKeys,registerStatus:'100E'}```

* Error in connecting to College DB: ```{error:"Trouble connecting to attendance database",errorCode:503,registerStatus:'1000E'}```

* Invalid ID: ```{error:true,errorCode:404,registerStatus:'400E'}```

* Student Already Registered: ```{"registerStatus": "800E","_deviceid": deviceID}```

* Unauthorized! if authkey is wrong: ```Status Code: 401, "<h1>Error 401: Unauthorized</h1>"```