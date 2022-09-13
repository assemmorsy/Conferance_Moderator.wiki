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
1. **id : uuid , unique**
2. **name : string , notNull --> uppercase each first letter**
3. **email: string , unique , notNull**
4. **phoneNumber: string , unique , notNull**
3. **password: string  , hashed**
4. **regesterd: boolean and _Virsual Column_ --> true if password !== null**
5. **dead:boolean**
6. **jobTitle: string**
7. **university: string**
8. **placeOfWork: string**
9. **imagepath: string / url**
10. **scientificDegreeId : integer , foregin key**
11. **specialtyId : integer , foregin key**
