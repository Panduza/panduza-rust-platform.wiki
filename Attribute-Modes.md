

Alert management
_/devices/{name} => topic = "",  alert = "" 

Comment relier une alerte dans "_" avec un ID de requête



For RW attributes

/cmd


/att 

si ok

```json
{
   "value" : any
}
```


si ko

```json
{
   "value" : any
   "error_string"
}
```

/att = 7
SET -> /cmd = 8
Wait on /att or /err => att =>OK, /err => KO

... -> probleme donc l'ATT ne passe pas à 8 => alerte sur topic de l'instance




### ACK

When /cmd request is sent on RW.
Client must wait 2 conditions:
- message recieved on att
- payload is the same as /cmd request









