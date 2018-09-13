## Using Services

### Get all services
***
```batch
var runningServices "cs.services list"
for /F "tokens=*" %A in (var.runningServices) do (
echo %A
)
```

### Get Service Details
***
```batch
var data "cs.services get [serviceName]"
for /F "tokens=*" %A in (var.data) do (
echo %A
)
```
### Stop a service
***
```
cs.services stop [serviceName]
```
### Start a service
***
```
cs.services start [serviceName]
```
### Disable a service
***
```
cs.services disable [serviceName]
```
