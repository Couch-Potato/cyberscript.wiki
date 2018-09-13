## Configuring the registry

### Create a registry key

***

```
cs.registry add [keyLocation] [keyName] [keyValue]
```
**Example**

```
cs.registry add Computer\HKEY_LOCAL_MACHINE\SOFTWARE\newKey thisKeyName somevalue
```

### Edit a current registry key

***

```
cs.registry set [keyLocation] [keyName] [keyValue]
```
**Example**
```
cs.registry set Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Google\Chrome\NativeMessagingHosts\com.microsoft.browsercore (Default) someRandomValue
```
