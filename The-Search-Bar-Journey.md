So, still trying to figure the good way to do it.

Here is the dummy version : 

Add the basic search form to the layout index (views/layout.pug) : 

>                  form(method='get' action='/search')
>                   input#search.form-control(type='text' placeholder='Search
>                   name='search' required='true' value=(undefined===book ? '' : book.title))
>                   button.btn.btn-primary(type="submit" action="/search")

Add the route for the search query (routes/index.js)

               var book_controller = require('../controllers/bookController');
               //Implement dummy search page
               router.get('/search', book_controller.search);

Add the function (handler) to the book controller (could be a search controller eventually) (controllers/bookController)
>              // Dummy search function
>              exports.search = function(req, res, next) {
>                  res.send('NOT IMPLEMENTED: Search Page: '+ req.query.search);
>              }

Notice the usage of `req.query` instead of the more widespread `req.params`. 
This is because the form get method returns this type of url => `?search=item`