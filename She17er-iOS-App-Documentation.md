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

This is still under development. Currently 2 screens are passing information to 1 view controller. This is an unstable solution as it does not store data from both screens concurrently, only storing the information of the present screen. 
This needs to be changed to a 2 screen -> 2 view controller model, where information is flowing from one view controller to the next. 

Refer to this: https://www.youtube.com/watch?v=m2aN0mMMegU
for instructions

## INCOMPLETE

There is **no** validation done, to check if the user entered all the details correctly. (Should be changed) 

The login has not been completed. This would work the same way with the Alamofire library as done in registration. Not completed due to error identified in GET request in API (refer to API documentation for more details). 

