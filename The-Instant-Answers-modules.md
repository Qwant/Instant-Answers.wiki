There are different types of Instant Answers modules. Some of them fetch their data from third party APIs, others from local or external data sets. Some IA don't even require any data set and can just be tools that do simple operations.

In the beginning of our Open Source adventure, we decided to only allow contributions to IA that require local or no data sets at all. We call those "**Server-side IAs**". We plan on opening the other types of IA in the near future.

### How do they work?

Each instance of an Instant Answer module runs as a service on Qwant's search engine.
Depending on the type of Instant Answer you're developing, there might be some specifities you need to know.

#### Server-side Instant Answers

Server-side IAs are Instant Answers that don't require data from a third party API or any external data set.
The result of a Server-side IA is calculated entirely locally. The workflow is pretty simple:

// TODO: Schema with steps: 1 = users enter query, 2 = Qwant finds the matching IA, 3 = Qwant displays the IA results

Behind the scene, the code running a Server-side Instant Answer is pretty simple and relies on a mix of Node.js and doT.js for template files.

Let's break down one of our existing Instant Answers to see what kind of files we are working with!

##### Encryption IA

The Encryption Instant Answers gives a user a hash for a given string and encryption method. For example:

[IMG]

Here are the main files for the Encryption IA. You can see each file on our github repository, by clicking on it.

| File | Purpose |  |
| --- | --- | --- |
| encryption.js<br/>(src/modules/encryption/encryption.js)  | This file is the main JS file of the module and initializes it with several options (trigger word, trigger type, flags...)<br />It also calculates the answer to the user's query. | NEEDED |
| encryption.dot<br />(src/modules/encryption/public/encryption.dot) | This is the template file, where is defined the HTML that will be displayed inside the ribbon on the results page. | NEEDED |
| Language files:<br />br.po, co.po, de.po, en.po, eu.po, fr.po<br />(src/modules/encryption/lang_src/*.po) | PO files are catalogs or dictionnaries for gettext messages. We need them to translate some of the things our IA might display so that every Qwant user can take full advantage of our IAs. | NEEDED |
| encryption.css<br />(src/modules/encryption/public/css/encryption.css) | To format the layout defined in the template file, we need this CSS file. | OPTIONAL |

Some Instant Answers will also have other files. For example, if you need a JavaScript file to interact with your templated HTML, you can specify it in your main js file (here, encryption/encryption.js). Take a look at the Timer and Unit Converter Instant Answers to have a better idea of what you can do.

###### /!\ DO NOT RENAME THE FILES /!\

These files have specific names that are derived from your IA's name. These names must not be changed. They are the link between your IA and our core code, and everything works thanks to that naming convention.

Let's now see how you can ************fork************ the project, ************generate************ your IA and these files, and start ************contributing************!