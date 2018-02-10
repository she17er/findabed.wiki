## Done

The iOS app has untested functionality to post a new user to the database. 

> "username": userNameTxtField!,
> "age": ageTxtField!,
> "gender": genderTxtField!,
> "vet_S": veteranTxtField!,
> "contact": [
>     "phone": phoneTxtField!,
>     "email": emailTxtField!
> ],
> "password": pwdTxtField!,
> "role": roleTxt,

Here is the user model that is passed. 

## INCOMPLETE

There is **no** validation done, to check if the user entered all the details correctly. (Should be changed) 

The login has not been completed. This would work the same way with the Alamofire library as done in registration. Not completed due to error identified in GET request in API (refer to API documentation for more details). 

