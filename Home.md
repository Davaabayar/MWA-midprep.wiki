Welcome to the MWA-midprep wiki!
This [JSON](http://mumstudents.org/cs572/lecture09/zips.zip) file contains a list of all the zip codes in the US. Import it into your MongoDB (`mongoimport`). Use the **Aggregation Framework** to write 4 different queries.
```javascript
{ 
    "_id" : "52556", 
    "city" : "FAIRFIELD", 
    "loc" : [ -91.957611, 41.003943 ], 
    "pop" : 12147, 
    "state" : "IA" 
} 
```

**1. Find all the zip codes in Iowa state.** [more](https://github.com/maharishi-university/mwa-homework-09-mongodb-03-Davaabayar/wiki/1.-Find-all-the-zip-codes-in-Iowa-state.)
```javascript
db.zips.aggregate([{$match:{"state":"IA"}},{$project:{"zipcode":"$_id","_id":0}}])
```
**2. Find all the zip codes with a population less than 10,000.** [more](https://github.com/maharishi-university/mwa-homework-09-mongodb-03-Davaabayar/wiki/2.-Find-all-the-zip-codes-with-a-population-less-than-10,000.)
```javascript
db.zips.aggregate([{$match:{"pop":{$lt:10000}}},{$project:{"zipcode":"$_id","_id":0}}])
```
**3. Find all cities that have more than one zip code, sort the results by state and city name.** [more](https://github.com/maharishi-university/mwa-homework-09-mongodb-03-Davaabayar/wiki/3.-Find-all-cities-that-have-more-than-one-zip-code,-sort-the-results-by-state-and-city-name.)
```javascript
db.zips.aggregate([{
    $group:{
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
**4. Display the least populated city in each state** [more](https://github.com/maharishi-university/mwa-homework-09-mongodb-03-Davaabayar/wiki/4.-Display-the-least-populated-city-in-each-state)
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
