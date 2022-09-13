## Doctor EndPoints :
1. **create doctor**
2. **update doctor (take id)**
3. **delete doctor (take id)**
4. **read doctor (take id)**
5. **login doctor**
6. **signup doctor**
7. **logout doctor**
8. **update profile image (take id)**


## Doctor Entity has field : 
****id : uuid , unique****
**name : string , notNull --> uppercase each first letter**
**email: string , unique , notNull**
**phoneNumber: string , unique , notNull**
**password: string  , hashed**
**regesterd: boolean and _Virsual Column_ --> true if password !== null**
**dead:boolean**
**jobTitle: string**
**university: string**
**placeOfWork: string**
**imagepath: string / url**
**scientificDegreeId : integer , foregin key**
**specialtyId : integer , foregin key**
