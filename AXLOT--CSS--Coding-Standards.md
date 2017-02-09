#How we work.
In AXLOT we chose Sass to generate our CSS. In all the projects we participate in, unless otherwise specified by the client, the css must be generated, and maintained through Sass. Even if we find ourselves styling for example a third-party tool that only supports css, we must create a project with sass to generate and maintain the css.
Therefore this document is mainly based on sass and its characteristics.

##Minification
Unless we are working with a framework, or cms like Drupal or Wordpress, that has integrated its own css minifier. The css that we generate with sass, should be minified once development is completed and before being deployed to the client.

##Structure
The structure of the style sheet is key for the subsequent maintenance, over the years we have created an internal mini framework that has allowed us to create a base structure that serves as boilerplate.
(See Sass Project kickstart repository) We are checking if this structure should not be replaced by compass, to take advantage of its already traveled path. 
**When you are extending the base structure always remember:**

* Organize Elements on the Stylesheet from Top to Bottom. This also applies to included sass files in the main sass file.

* Order properties inside the selectors in Alphabetical order.

* Always group selectors that have the same properties, and write additional rules for that little differences. Avoiding redundancy helps maintenance. 

##Naming conventions
This applies both to file names and to selectors within sass files.

**Choosing names:** Names should be descriptive, generic when possible and above all should serve to self document. As a rule of thumb when it is necessary to add a comment above a selector means that a good name has not been chosen.

**Separate words only with dashes:** As our two main languages ​​php and javascript do not accept dashes in variable names, it is a good difference to use our class names with dashes. This is also consistent with the properties of css since they use dashes to separate words. Sass variables when they contain more than one word use dashes (note that sass does not differentiate between dash and underscore for variable names http://justnorris.com/dashes-and-underscores-in-sass-scss/ )

**When to use underscores:** Only use underscores to prefix scss files names, to prevent the compiler from generating css files for them.

###Sass Specific coding standards

Coming Soon.