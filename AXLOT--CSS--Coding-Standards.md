#How we work.
In AXLOT we chose Sass to generate our CSS. In all the projects we participate in, unless otherwise specified by the client, the css must be generated, and maintained through Sass. Even if we find ourselves styling for example a third-party tool that only supports css, we must create a project with sass to generate and maintain the css.
Therefore this document is mainly based on sass and its characteristics.

##Minification
Unless we are working with a framework, or cms like Drupal or Wordpress, that has integrated its own css minifier. The css that we generate with sass, should be minified once development is completed and before being deployed to the client.

##Structure
The structure of the style sheet is key for the subsequent maintenance, over the years we have created an internal mini framework that has allowed us to create a base structure that serves as boilerplate.
(See Sass Project kickstart repository) We are checking if this structure should not be replaced by compass, to take advantage of its already traveled path.
