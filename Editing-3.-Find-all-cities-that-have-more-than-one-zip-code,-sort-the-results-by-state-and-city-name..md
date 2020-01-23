```javascript
db.zips.aggregate([
    {$group:{
        _id:{"state":"$state","city":"$city"},
        "n":{$sum:1}}},
    {$match:{
        "n":{"$gt":1}}},
    {$sort:{
        "_id.state":1,"_id.city":1}},
    {$project:{
        "state":"$_id.state","city":"$_id.city","N":"$n",_id:0}
}])
```
```json
{ "_id" : { "state" : "AL", "city" : "ANNISTON" }, "state" : "AL", "city" : "ANNISTON", "n" : 2 }
{ "_id" : { "state" : "AL", "city" : "BIRMINGHAM" }, "state" : "AL", "city" : "BIRMINGHAM", "n" : 16 }
{ "_id" : { "state" : "AL", "city" : "CENTER POINT" }, "state" : "AL", "city" : "CENTER POINT", "n" : 2 }
```
