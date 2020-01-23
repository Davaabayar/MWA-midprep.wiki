```javascript
db.zips.aggregate([
    {$group:{
        _id:{"state":"$state","city":"$city"},
        "population":{$sum:"$pop"}
    }},
    {$sort:{
        "_id.state":1,
        "population":1
    }},
    {$group:{
       _id:"$_id.state",
       "city":{$first:"$_id.city"},
       "population":{$first:"$population"}
    }},
    {$sort:{"_id":1}}
])
```
**Phase 1**
Group by state and city and find total population for each city
```javascript
{$group:{
    _id:{"state":"$state","city":"$city"},
    "population":{$sum:"$pop"}    
}},
```
```json
{ "_id" : { "state" : "VT", "city" : "EDEN" }, "population" : 913 }
{ "_id" : { "state" : "PA", "city" : "FLOURTOWN" }, "population" : 4284 }
{ "_id" : { "state" : "WV", "city" : "BRIDGEPORT" }, "population" : 11747 }
{ "_id" : { "state" : "KY", "city" : "OMAHA" }, "population" : 336 }
{ "_id" : { "state" : "TN", "city" : "ALTAMONT" }, "population" : 988 }
{ "_id" : { "state" : "AL", "city" : "BENTON" }, "population" : 1396 }
```
**Phase 2**
Sort prev result by state and population increasing order
```javascript
{$sort:{
    "_id.state":1,
    "population":1
}},
```
Then we have for all cities in a state is ordered by population, city with least population comes first for each state
```json
{ "_id" : { "state" : "AL", "city" : "ALLEN" }, "population" : 0 }
{ "_id" : { "state" : "AL", "city" : "MORVIN" }, "population" : 24 }
{ "_id" : { "state" : "AL", "city" : "CARLTON" }, "population" : 30 }
{ "_id" : { "state" : "AL", "city" : "GLENWOOD" }, "population" : 109 }
{ "_id" : { "state" : "AL", "city" : "PRAIRIE" }, "population" : 112 }
{ "_id" : { "state" : "AL", "city" : "AXIS" }, "population" : 140 }
{ "_id" : { "state" : "AL", "city" : "FRANKLIN" }, "population" : 154 }
{ "_id" : { "state" : "AL", "city" : "CLOPTON" }, "population" : 157 }
{ "_id" : { "state" : "AL", "city" : "BLACK" }, "population" : 183 }
{ "_id" : { "state" : "AL", "city" : "RANGE" }, "population" : 208 }
{ "_id" : { "state" : "AL", "city" : "MAGNOLIA" }, "population" : 222 }
{ "_id" : { "state" : "AL", "city" : "ECHOLA" }, "population" : 223 }
{ "_id" : { "state" : "AL", "city" : "HOLLYTREE" }, "population" : 260 }
{ "_id" : { "state" : "AL", "city" : "BIGBEE" }, "population" : 264 }
{ "_id" : { "state" : "AL", "city" : "MUSCADINE" }, "population" : 265 }
{ "_id" : { "state" : "AL", "city" : "DICKINSON" }, "population" : 272 }
{ "_id" : { "state" : "AL", "city" : "PRINCETON" }, "population" : 273 }
{ "_id" : { "state" : "AL", "city" : "WARD" }, "population" : 274 }
{ "_id" : { "state" : "AL", "city" : "VINCENT" }, "population" : 295 }
{ "_id" : { "state" : "AL", "city" : "GAINESTOWN" }, "population" : 301 }
```
**Phase 3**
Group by state and for each state get first city name and population. Note $first operation is used for both field
```javascript
{$group:{
    _id:"$_id.state",
    "city":{$first:"$_id.city"},
    "population":{$first:"$population"}
}},
```
```json
{ "_id" : "NJ", "city" : "IMLAYSTOWN", "population" : 17 }
{ "_id" : "NY", "city" : "EAST SPRINGFIELD", "population" : 0 }
{ "_id" : "SC", "city" : "QUINBY", "population" : 0 }
{ "_id" : "IL", "city" : "ANCONA", "population" : 38 }
{ "_id" : "MO", "city" : "BENDAVIS", "population" : 44 }
{ "_id" : "WI", "city" : "CLAM LAKE", "population" : 2 }
{ "_id" : "MT", "city" : "HOMESTEAD", "population" : 7 }
{ "_id" : "RI", "city" : "CLAYVILLE", "population" : 45 }
{ "_id" : "AL", "city" : "ALLEN", "population" : 0 }
{ "_id" : "GA", "city" : "FORT STEWART", "population" : 0 }
```
**Phase 4**
Last touch is to sort by state name.
```javascript
 {$sort:{"_id":1}}
```
```json
{ "_id" : "AL", "city" : "ALLEN", "population" : 0 }
{ "_id" : "CT", "city" : "EAST KILLINGLY", "population" : 25 }
{ "_id" : "DC", "city" : "PENTAGON", "population" : 21 }
{ "_id" : "DE", "city" : "BETHEL", "population" : 108 }
{ "_id" : "FL", "city" : "CECIL FIELD NAS", "population" : 0 }
{ "_id" : "GA", "city" : "FORT STEWART", "population" : 0 }
{ "_id" : "IA", "city" : "DOUDS", "population" : 15 }
{ "_id" : "IL", "city" : "ANCONA", "population" : 38 }
{ "_id" : "IN", "city" : "WESTPOINT", "population" : 145 }
```