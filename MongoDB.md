## Enable query logging 
```
use orion
#switched to db orion
db.setProfilingLevel(2)
#{ "was" : 0, "slowms" : 100, "sampleRate" : 1, "ok" : 1 }
#perform some operation
db.system.profile.find().pretty()
#clear
db.system.profile.drop() #sic
```


## Create DB

```
use orion
db.entities.createIndex({ "_id.id": 1, "_id.type": 1 })
db.entities.createIndex({ "_id.id": 1 })
```

