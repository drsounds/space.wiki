Features is a fundamental concept of the Space CSS framework. It decouples different aspects of UI design into distinct 'mini frameworks' which augument the core directives of the Space framework. 

The framework is based on the 'core' feature, which defines directives for various CSS classes and their relation to the global framework directives. For example, the framework defines the overall kind of styling options like button, button-primary, button-secondary colors as defining button specififc CSS variables of what kind of 'active' color a specific prefix uses like primary, secondary, danger, warning etc.

Other frameworks then augment these directives with it's own characteristics like gradients, shadows, borders etc. with the use of the cutting edge CSS features like color-mix, linear-gradient, hsl(from ) etc. to accomplish a set of UI language features.

# Usage

The use is that you import the core framework first, and the global variables css file, then you import the features you want to use.

This mechanism could be compared to a rendering pipeline, consisting of set of imports of cascading CSS files, where each 'enabled' framework is a node of the renderin pipeline according to the order of import, eg. how they override. 

Every 'node' in this pipeline must be enabled in every 'element context' by encapsulating a feature inside a div element with a class consisting of that feature. The rendering of a certain feature can always be turned on or off by adding or removing the CSS class sp-<feature_id> to a parent element of the elements you want to style.

````html
<html>
  <head>

     <style>
     @import url("<project_dir>/css/variables.css"); /* Import variables */
     @import url("<project_dir>/css/features/core/index.css"); /* Import the core framewore (Required) */
     @import url("<project_dir>/css/features/flat/index.css"); /* Import flat the feature */
     </style>
   </head>
   <body class="sp-core"> <!-- Enable SP core rendering -->
      <div class="sp-flat"> <!-- Enable flat features for the elements inside this tag -->
          ... Markup
      </div>
   </body>
</html>
````

## Cross styling

This also enable a flexible approach where we can decide to turn a certain feature on a certain set of elements but not other like:

````html
<html>
  <head>

     <style>
     @import url("<project_dir>/css/variables.css"); /* Import variables */
     @import url("<project_dir>/css/features/core/index.css"); /* Import the core framewore (Required) */
     @import url("<project_dir>/css/features/flat/index.css"); /* Import flat the feature */
     @import url("<project_dir>/css/features/skeudomorph/index.css"); /* Import flat the feature */
     </style>
   </head>
   <body class="sp-core"> <!-- Enable SP core rendering -->
      <div class="sp-flat"> <!-- Enable flat features for the elements inside this tag -->
        <button class="btn btn-primary">Flat button</button>
        <div class="sp-skeudomorph">
          <button class="btn btn-primary">3D-Button</button> <!-- 3d button -->
        </div>
      </div>
   </body>
</html>
````

# External features

This means by the way external developers easily can make augmentations to the framework and then refer them to the import (aka. 'rendering pipeline'):

````html
<html>
  <head>

     <style>
     @import url("<project_dir>/css/variables.css"); /* Import variables */
     @import url("<project_dir>/css/features/core/index.css"); /* Import the core framewore (Required) */
     @import url("<project_dir>/css/features/flat/index.css"); /* Import flat the feature */
     @import url("<project_dir>/css/features/skeudomorph/index.css"); /* Import flat the feature */
     @import url("https://example.com/space_feature_cool2/css/features/cool2/index.css"); /* Import flat the feature */
     </style>
   </head>
   <body class="sp-core"> <!-- Enable SP core rendering -->
      <div class="sp-flat"> <!-- Enable flat features for the elements inside this tag -->
        <button class="btn btn-primary">Flat button</button>
        <div class="sp-skeudomorph">
          <button class="btn btn-primary">3D-Button</button> <!-- 3d button -->
        </div>
      </div>
   </body>
</html>
````

On this way, the Space framework is like a 'plugin system' for styling, allowing developers to easily build upon this framework and adjust it for it's own design token need.

# Import with bundling

Although this framework is pure css based, it should work in bundling environments like React.JSX such: (This is a theoretical concept yet)

App.js
````jsx
...

import 'space-css-framework/css/variables.css'
import 'space-css-framework/css/features/core/index.css'
import 'space-css-framework/css/features/flat/index.css'
import 'styles/css/custom-space-feature/index.css';

...

export default function App() {
    return (
       <div className="sp-core">
            <div className="sp-flat">
               <button className="button button-default">Button</button>
               <div className="sp-custom-feature">
                   <button className="button button-default">Button 2</button>
               </div>
            </div>
       </div>
    )
}
````

