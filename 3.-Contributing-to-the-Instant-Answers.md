### Git and Github

If this is the first time you're contributing to an open-source project, this might also be the first time you'll encounter **Git** and/or **Github**.

Git is a version control system (VCS) ; it's a tool used to track changes made in computer files and coordinate work between collaborators. Multiple people can work on the same codebase without worrying on impacting another one's work. Git avoids conflicts and reenforce data integrity.

Github is a web-based hosting service that integrates Git and other features like code reviewing or issue tracking. You're on Github if you're reading this! All of our open-source repositories are hosted on Github, and contributing to our project starts here.

#### Forking & Cloning

In order to collaborate on Qwant's Instant Answers, you will need to [create an account](https://github.com/join) on Github. 

Once you have created your account and fiddled a little bit with Github's interface, it's time to get to work!

Contributing to a project means, ultimately, that you are going to make changes to its codebase. To do that without impacting anybody else, you will have to [fork a repository](https://help.github.com/articles/fork-a-repo/), which means copying the repository on your own Github account, and then Clone it.

[Cloning a repository](https://help.github.com/articles/cloning-a-repository/) means you will have a local copy of the files, on your development machine, and you will be able to edit them.

#### Branches

A branch is an independent line of development. It's a way to have different versions of your code, in the same folder.

Every repository has a "master" branch, which is the default one. By convention, the "master" branch shouldn't be used for development. It's where every changes will be merged once they are reviewed and deemed valid.

Git allows you to create as many branches as you want, which is useful if you have to work on multiple issues at the same time.

[Creating a branch](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) is your next step. Name it whatever you want, but keep in mind that a clear name makes searching and reviewing easier.

#### Committing

Once you have created your branch, you are free to start making changes to the project. You can either:

* Create your own IA
* Contribute to an existing IA

After your changes have been made, you're going to want to save it on the server, so that everyone can access it and track your changes. It's called _Committing_ and it only takes [a few simple commands](https://www.atlassian.com/git/tutorials/saving-changes).

### Dependencies

So you know how to fork, clone, create a branch and push your code for us to review it. Now, you must be wondering how to actually do your work and make your changes. It's pretty simple, but you must follow a few steps and setup your environment before you're actually ready to do some coding.

#### Node.js

The first thing you'll need in order to make our project work is [Node.js](https://nodejs.org/).

Node is an open-source platform for building fast and scalable applications using JavaScript code server-side.

Go to [http://nodejs.org](https://nodejs.org/) and download Node.js for your operating system. Once you've downloaded it, install it.

#### npm

npm is Node.js package manager, which allows you to import in any Node.js project thousands of open-source libraries that can help you achieve what you have in mind. For example, the **Encryption** module uses the [sha.js](https://www.npmjs.com/package/sha.js) package to generate its hashes.

npm comes with Node.js so you won't have to install it.

#### Git

In order to be able to use Git, you'll need to install it. We recommend getting [the official Git](https://git-scm.com/downloads), which comes with everything you will need. If you are on Windows, Git for Windows comes with a useful tool: Git Bash. Git Bash is a terminal environment that emulates BASH and allows you to use the "git" command line, just as if you were on any LINUX and UNIX environments.

Now that you have all of these tools, we can start having some fun.