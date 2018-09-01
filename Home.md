TEST APP for using in payment-gateway to store data in mongo DB


var express = require('express')
var app = express()
var mongoose = require('mongoose'),
    Schema = mongoose.Schema,
    autoIncrement = require('mongoose-auto-increment');
 

app.get('/', function (req, res) {

    var connection = mongoose.createConnection("mongodb://localhost/myDatabase",{useNewUrlParser: true});
    
    autoIncrement.initialize(connection);
    
    var bookSchema = new Schema({
        title: String,
        genre: String
    });
 
    bookSchema.plugin(autoIncrement.plugin, 'Book');
    var Book = connection.model('Book', bookSchema);
    

    let msg = new Book({
        title: 'fsdfdsfDA.LOVELACE@GMAIL.COM',
        genre: 'M'
        })
        msg.save()
        .then(doc => {
            console.log(doc)
        })
        .catch(err => {
            console.error(err)
    })

    res.send('Hello World')
})

app.listen(3000)!
