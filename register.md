## Required Keys
 - **usernm**
   - The username of the person trying to register
 - **passwd**
   - The password of the person trying to register

## Example Provider Message
```
{
   "call" : "register",
   "usernm" : "demouser",
   "passwd" : "demopass"
}
```

## Example Provider Response
### On success:
```
{
    "resp" : true
}
```
### On failure:
```
{
    "resp" : false
    "reason" : "user already exists"
}
```
