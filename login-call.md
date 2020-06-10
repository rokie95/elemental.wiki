# login
## Required Keys
 - **usernm**
   - The username of the person trying to log in
 - **passwd**
   - The password of the person trying to log in

## Example Provider Message
```
{
    "call" : "login",
    "usernm" : "demouser",
    "passwd" : "demopass"
}
```

## Example Provider Responses
### On success:
```
{
    "resp" : true
}
```

### On failure:
```
{
    "resp" : false,
    "reason" : "user does not exist"
}
```

```
{
   "resp" : false.
   "reason" : "password is incorrect"
}
```
