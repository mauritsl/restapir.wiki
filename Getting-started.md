The only supported way of running Restapir is with Docker. First create an empty directory for your project and create the required directories:
```
mkdir test-project
cd test-project

mkdir endpoints links models scripts
``` 
The quickest way to get Restapir running is by a single `docker run` command:

```
docker run -d --name restapir -p 88:80 -v `pwd`:/app/data -e "restapir_logTo=console" -e "restapir_reload=1" restapir/restapir:2
```

This will start a Restapir instance which runs a local SQLite database and reads its config from the current directory.  You can access the GraphiQL interface on http://localhost:88/graphiql

To stop this application, run `docker stop restapir` followed by `docker rm restapir`.

Alternatively, you can create a `docker-compose.yml` file. This file contains a Docker configuration for a single project.. Create this file with the following contents:

```
version: '2'

services:
  restapir:
    image: restapir/restapir:2
    ports:
      - 88:80
    volumes:
      - ./:/app/data
    links:
      - mysql
    environment:
      restapir_reload: '1'
      restapir_database: mysql:root:password@mysql/restapir
  mysql:
    image: mysql:5.7
    environment:
      MYSQL_DATABASE: restapir
      MYSQL_USER: username
      MYSQL_PASSWORD: password
    ports:
      - 3306:3306
    volumes:
      - mysql:/var/lib/mysql

volumes:
  mysql:
    external:
      name: restapir_test_db
```

This example also includes a MySQL database for persistent storage. A volume is created to store the database. You must first create this database manually and then startup the application:

```
docker volume create --name=restapir_test_db
docker-compose up -d
```

Again, you can access Restapir on port 88. You may also access the database using your favourite application on localhost port 3306, with username “username” and password “password”.

You can stop the application with `docker-compose down`..

The logs are accessible via `docker logs -f restapir` (with first option) or `docker-compose logs -f restapir` (when using Docker compose). Stop watching the logs with ctrl + c. You will find the following lines in the logs:

```
A new secret key was generated and stored in data/secret.key
Admin token: 25YvTJb6pEUixsxl4eLoFvEFhVaDMngmkuLnDWL9bnYyOCa0qK9+neYsAkMGjo5c
```

You can confirm that the secret key is there by running `ls`. The secret key is used for generating the admin token and encrypting / decrypting data. You only get this output when no secret key was found, so you will not get it again on a restart. Save the admin token in a safe place. You need it for administrative tasks.

Now the application is running, you may try to execute the following query in the [GraphiQL](http://localhost:88/graphiql) interface:
```
{
  _modelsConfig {
    id
  }
}
```

This is an administrative query and responds with an “Unauthorized” error.  Authentication is not supported in this interface, but you may download the [GraphiQL | Apps | Electron](https://electronjs.org/apps/graphiql) app.  Open that application, fill in “http://localhost:88/graphql” as the GraphQL endpoint and click th “Edit HTTP headers” button.  Add a header with name “Authorization” and value “Bearer TOKEN”. Replace TOKEN by the admin token you got in the logs. Now run the query again in this app and verify that you are authenticated.

## Create your first model
Models define your data structure. Create a directory `models` and add a file `models/post.yml` with the following contents:

```
id: Post
description: Post
storage: Internal
properties:
  subject:
    type: string
    maxLength: 128
  body:
    type: string
required:
  - subject
  - body
```

When you are watching the logs, you will notice a line “Reloading models” on saving this file. This is because the “reload” environment variable was provided. It will also provide helpful errors when the config files are invalid. Remove the first line for example and see what happens.

If no errors appeared, you may try the following query in the GraphQL app:

```
{
  listPost {
    count
    items {
      id
      subject
    }
  }
}
```

That gives an empty list, since we have not created any items yet. Try the following query to create a post:

```
mutation {
  createPost(input:{
    subject: "Test",
    body: "Hello world"
  }) {
    id
  }
}
```

Running the first query again will now list the new post. You might check out the documentation explorer on the right to view the available fields and parameters.

## Create an endpoint
To create a new endpoint, add a file called `homepage.yml` in the endpoints directory.
```
id: Homepage
path: /
method: GET
script: PostsPage
params: {}
output:
  mime: application/javascript
  schema:
    type: object
```

Each callback is handled by a script, `PostsPage` in this example. We need to create that script as well. Create a file `users-page.scr` in the scripts directory:
```
# PostsPage

/posts = query {
  posts: listPost {
    items {
      id subject body
    }
  }
} pick /posts/items

/ = {
  body: /posts
}
```

Wait for the scripts to be reloaded (check the logs) and go to http://localhost:88/
You will now see the lists of posts in JSON format. This is useful for REST API endpoints, but not so for the homepage. Restapir can also serve basic HTML pages. Change the last lines to:
```
/ = {
  body: / handlebars ("{{#each posts}}<div>{{subject}}</div>{{/each}}")
}
```
Also change the output details in the `endpoints/homepage.yml`:
```
output:
  mime: text/html
  schema:
    type: string
```
Refresh the homepage. You will now see a list of the posts in HTML.

## Extending the GraphQL API
By default, the GraphQL API comes with the basic CRUD actions and all fields that are available in the model. You can extend the API by adding your own fields. These extensions are caled “links”. They link a field in the GraphQL schema to a script. Add a file `links/reading-time.yml`:
```
id: ReadingTime
context: Post
field: readingTime
script: ReadingTime
params: {}
variables: {}
outputSchema:
  type: integer
outputMultiple: false
```
And a script in `scripts/reading-time.scr`:
```
# ReadingTime

/body = query {
  Post(id: /parent/id) { body }
} pick /Post/body

/words = length /body split " "
/ = round /words * 0.3
```
Make a few changes to the PostsPage script. Add the `readingTime` field and add it to the Handlebars template. The result is:
```
# PostsPage

/posts = query {
  posts: listPost {
    items {
      id subject body readingTime
    }
  }
} pick /posts/items

/ = {
  body: / handlebars ("{{#each posts}}<div>{{subject}} ({{readingTime}} seconds)</div>{{/each}}")
}
```
You can view the result in the browser. All posts do have an estimated reading time added.
