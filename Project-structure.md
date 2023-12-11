The Space CSS framework consists of a tree structure of several vanilla CSS sub frameworks called features that creates a hiarchy of frameworks, that are propagated downwards by directives of css variables within class scopes which override parent variables. This means that the framework can be seen as a pipeline of different design features, that can be toggled according the needs.

Project structure 
````
project_folder/
  css/
    index.css <- Entrypoint to import to import the whole framework with all features
    variables.css <- File with global CSS variables for primary colors, background, foreground, paddings etc 
    features/
       <feature name>/
          index.css <- Entrypoint of the feature
          variables.css <- Feature specific variables
          ...
          components/
              forms/
                  index.css
                  control.css
                  ...
              index.css
              button.css
              ...
    
````

# Imports

The use of framework is done by importing the features you want to use

````html
<html>
  <head>

     <style>
     @import url("<project_dir>/css/variables.css"); /* Import variables */
     @import url("<project_dir>/css/features/core/index.css"); /* Import the core framewore (Required) */
     @import url("<project_dir>/css/features/flat/index.css"); /* Import flat the feature */
     </style>
   </head>
   <body class="sp-core">
      <div class="sp-flat">
          ... Markup
      </div>
   </body>
</html>
````




