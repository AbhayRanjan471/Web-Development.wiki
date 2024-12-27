Welcome to the Web-Development wiki!
-> cntrl+l    ##to clear the db
-> switched to db db-name  ##will switch to new Db and if not will create one
-> db.students            ## will create a collection of name student
-> db.student.insertOne({name: "jhone", age: 12})   ##to insert value
-> db.student.find()       ## this will find all the doc inside the student collection
-> db.student.updateOne({name:"sam"}, {$set:{idCard:{hasPanCard:false, hasAdharCard:true}}})   ## this will search {name:"sam} in the doc , if we got the doc , it will $set new field to sam ie; idCard

-> db.student.findOne({name:'sam'})     ## this will find whose name is 'sam' in the doc and will give all the details related to it
 