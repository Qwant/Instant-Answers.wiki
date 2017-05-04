We're going to assume that you have all the [dependencies](https://github.com/Qwant/Instant-Answers/wiki/3.-Contributing-to-the-Instant-Answers) needed and already forked the repository on Github. If you haven't, [follow these steps](https://help.github.com/articles/fork-a-repo/) to do so.

### Git clone

Clone the repository you just forked on your account. To do so, go to the repository, and copy the clone link, which should look like something like that:

[IMG]

Then, in your terminal, or in Git Bash, navigate to your working directory (where you want the project to be saved) and clone the repository inside it by typing:

`git clone git@github.com:your_username/qwant-ia-serverside.git`

You should now have a local copy of the Instant Answers project.

### Running Instant Answers

Running Qwant's Instant Answers means that you'll have a local server running and serving you the data calculated and processed by the different modules. You will need to run it to test your changes.

Before actually starting the server, you will need to install some dependencies. Node.js and its package manager (npm) come in handy in that task in that you don't have to anything except type one single command at the project's root (/path/to/qwant-ia-serverside) :

`npm install`

This, thanks to the **package.json** file, will install all the needed dependencies you'll need to run the project without errors.

Once every dependency has been installed (this could take a few minutes), just type in:

`npm start`

This should do a bunch of pre-processing tasks, thanks to Grunt, and then launch the server. You should see something like:

[IMG]

As you can see, the server is running and is listening to the port 3002. If you open your browser and go to http://localhost:3002, you should see an error saying "_No query given_":

[IMG]

This is normal. The server is waiting for a query to handle. To test your IA, you can directly type in your query in the URL, like this:

`http://localhost:3002/?q=sha256+no+tracking`

This should print an answer like this one:

[IMG]

As you can see, the IA server detected that we were looking for the **encryption** module, because our keyword, **sha256**, was detected in the query.

The response contains several information, such as where some public files should be (for proper display), the status of the query and of course the result of the query ("**data**" field).

There are other useful informations in the response, but we will cover them later.

### How do I create my own IA now?

To create your own IA, we've added a tool to our project that will generate every file you will need, at the right place. To use this tool, type in:

`node bin/ia-new`

and follow the steps. You should see a bunch of files get generated. This is where the fun really starts!