
This page will walk through the process of building a simple blog backend using Adipisici.

## Setting up a Project for Adipisici

**Install Global Dependencies**

First be sure that NodeJS and MongoDB are installed globally on your machine. See the installation page of this wiki for more details.

**Setup Project**

First off let's create and enter a new directory to put the project in, and give it a sub-directory for database files.

    >> mkdir myBlog
    >> cd myBlog
    >> mkdir database

Now let's initialize a new npm project.

    >> npm init
It will ask a million questions, feel free to give it as much or as little information as you want. Using the default values for just about everything should be fine. The only one question you need to take seriously is:

    entry point: (index.js)

This is the path to the main javascript file that your backend will launch from. Typically index.js or app.js are pretty mush the standards, but it doesn't matter, just remember what you put.

**Install Local Dependencies**

Now install expressJS and the MongoDB drivers for NodeJS locally inside your project using the commands:

    >> npm install mongodb --save
    >> npm install express --save

Much more detailed install instructions are provided on the install page of this wiki.

**Install Adipisici**

Now let's install Adipisici under `lib/adipisici` using the command:

    >> git clone https://github.com/rpbeltran/Adipisici-CMS.git lib/adipisici

## Coding up a backend

Now we're ready to start coding the backend. Create a new javascript file in your project directory that matches the name you used for `end point` when you ran `init npm` (This is usually `index.js` unless otherwise specified. Check inside package.json if you forget).

First thing we're going to do is import the Adipisici class Using the following code:

    // Require Adipisici
    Adipisici = require( './lib/adipisici/lib/adipisici.js' );

Note that while this line is long and annoying for now, it will be shortened when 1.0 is released on NPM to `require( 'adipisici' )`

Now we will instantiate a new Adipisici object with:

    // Create and initialize Adipisici server
    my_backend = new Adipisici( "My Blog", "mongodb://localhost:27017/myblog", 8080 );

This creates a new Adipisici object that will serve as the backend for the blog. The first parameter is the name of the application ( in this case "My Blog" ), the second argument is the url to connect to the database. We are using a locally hosted mongodb instance on port 27017, and we want our data stored in a database called "myblog", and so our url is `"mongodb://localhost:27017/myblog"`. The third and final parameter is the port you want your backend server to listen over, in this case 8080.


**Connect to database**

Now we need to connect to the database. We can do that by adding:

    // Data Modeling
    my_backend.database.initiate_connection();

**Data Modeling**

Now that's simple enough, but the database needs to know what kind of data it can expect to receive. In Adipisici, data is modeled using templates called "data forms". Dataforms can be created by calling `my_backend.createDataForm( form_name, template_JSON )`, but we can not safely call this function until we know that the database is ready. To solve these types of problems, most functions in Adipisici return ES6 promises, and so they are "thenable". If you aren't familiar with promises, I recommend finding a complete [tutorial](https://scotch.io/tutorials/javascript-promises-for-dummies), but for now we can get by changing the last line to:

    // Data Modeling
    my_backend.database.initiate_connection().then( function( ) { // executes after database ready
        my_backend.createDataForm( 'blog_post',
            {
                name : {
                    required: true
                },
                url : {
                    required: true,
                    unique: true
                },
                content : {
                    required: true
                },
                summary : {
            	    required: false
                }
            }
        );
    }).catch( function( error ) {
        console.log( error );
    });

Now there's a lot more going on in this one. This creates a new data form called "blog_post" and provides it a template for modeling data. The template is a JSON object, and each key defines a field of data in the template. 

In this case we are saying that our database is going to need to store blog posts, and that each blog post has a name, url, content, and summary field. Notice that each field has a JSON object attached to it containing further attributes of the data field.

Our example also catches and logs any errors. These may occur if the database fails to connect, or if there is an error creating the data_form (the former being more likely).

**Implement Endpoints**

Now that we know what the data looks like, let's implement some endpoints for basic CRUD (create, read, update, and delete) operations. These will allow us to add new blog posts, retrieve them, modify them, and delete them. Endpoints are 

*Creating and Editing Blog Posts*

The first endpoint we add will be for upserting (upsert = update if exists else insert) blog posts.

    my_backend.server.createEndpoint( 'put', '/blog/:blog_url', function(request ) {
        return my_backend.format( 'blog_post', request.body ).then( function( entry ) {
            my_backend.database.upsert( 'blog_post', { url : request.params.blog_url }, entry );
        } ) ;
    } );

Lets first look at the outermost call here:

    my_backend.server.createEndpoint( 'put', '/blog/:blog_url', function(request ) {
        // Executes for “put” requests sent to the url ”/blog/:blog_url”

        // The body of this must be a promise which calls resolve with the desired message 
        // to be returned from by the server to the client making the request
    }

This code block tells the backend to listen for “put” requests sent to the url `”/blog/:blog_url”`. HTTP specifies a handful of request types (most famously get and post) which we can use, and "put" is one of them. Notice the colon in ":blog_url", which creates a wildcard token that can later be access. You can imagine that a blog could have many posts, and each with their own url. This url string would match for example "/blog/my_first_post" and the blog_url ("my_first_post") would be available to the function called as `request.params.blog_url`.

Moving inwards, we seeEach of these requests returns:

    return my_backend.format( 'blog_post', request.body ).then( function( entry ) {
        // Upsert is performed here.
    } ) ;
    
`my_backend.format( form_name, request_body )` is a function of the adipisici object which puts applies the request body to the data form template of the specified data form. It makes sure that required fields are all included, and applies any default values as necessary. It returns a promise that calls resolve with the modified entry given that there were no problems. Inside this function is the actual upsert operation:

    my_backend.database.upsert( 'blog_post', { url : request.params.blog_url }, entry );

This upserts our entry into the database's collection of `blog_post` data_form objects. The second parameter `{ url : request.params.blog_url }` specifies the field[s] that shall be used to check if the entry already exists. urls must be unique for future operations, and so they are the ideal choice.

*Retrieve a Blog Post*

Now that we can write posts, let's learn to read them. Our code for this endpoint looks like:

    // Retrieve a specied blog post
    my_backend.server.createEndpoint( 'get', '/blog/:blog_url', function(request ) {
        return my_backend.database.find( 'blog_post', { url : request.params.blog_url } );
    } );

After reading about how the upsert endpoint works, this one should follow fairly intuitively. We use the get method this time, and since there is no body to the request and so we do not have to perform a format operation as we did earlier. As we proceed try to notice the similar structure between each endpoint.

*Retrieve all Blog Posts*

Similar structure to returning a precified blog post, and again using the get method, just a different database command.

    // Retrieve all blog posts
    my_backend.server.createEndpoint( 'get', '/blog', function(request ) {
        return my_backend.database.allDocuments( 'blog_post' );
    } );

Notice that we don't specify a specific blog_url this time in our url since we really don't need one.

*Delete a Blog Post*

By now hopefully the basic patterns are catching on.

    // Delete blog post
    my_backend.server.createEndpoint( 'delete', '/blog/:blog_url', function(request ) {
        return my_backend.database.delete( 'blog_post', { url : request.params.blog_url } );
    } );

The http 'delete' method is the obvious choice here, and database.delete( data_form_name, search_query ) gets the job done.


## Run it

First prepare the database by running the command:

    >> mongod --dbpath=./database

Closing this process in terminal ends the database, so prepare to switch to a new tab in Terminal. 

You can now launch your backend server with 

    >> node index.js

You can automate this command with npm by adding the following to you `package.json` file:
 
    "scripts": {
        "start": "node ./app.js"
    }

and running

    >> npm start

Note: database must still be running

**Testing Endpoints**

//todo: Instructions on how to test in postman here