Stumbling upon [this blog post](https://stackoverflow.com/questions/28775051/best-way-to-perform-a-full-text-search-in-mongodb-and-mongoose)
I've modified the book model adding this line (models/book.js) just before the export : 

> // Make an index
> BookSchema.index({title: 'text'});

Now the search function looks like this : 

> // Dummy search function
> exports.search = function (req, res, next) {
>     Book.find({$text: {$search: req.query.search}}).exec(function (err, book) {
>         res.send('NOT IMPLEMENTED: Search Page: ' + book);
>     })
> }

On the webpage, it results like this : 
For defined documents : 
> NOT IMPLEMENTED: Search Page: { _id: new ObjectId("6298234d41277035e0cd927e"), title: "The Wise Man's Fear (The Kingkiller Chronicle, #2)", author: new ObjectId("6298234c41277035e0cd926c"), summary: 'Picking up the tale of Kvothe Kingkiller once again, we follow him into exile, into political intrigue, courtship, adventure, love and magic... and further along the path that has turned Kvothe, the mightiest magician of his age, a legend in his own time, into Kote, the unassuming pub landlord.', isbn: '9788401352836', genre: [ new ObjectId("6298234d41277035e0cd9277") ], __v: 0 }

For undefined documents:
> NOT IMPLEMENTED: Search Page: 

(Yes, nothing.)

I guess I'll take it like this. I reckon, it might not be the ultimate way of doing things, but I've already spent many days on this problem and it was driving me crazy. Men I wish someone does a clear tutorial on how to do this since it's such a common thing. But the thing is is there actually are tutorials it's just that it doesn't seem to work when I try it. PRobably my fault but yeah... whatever.
