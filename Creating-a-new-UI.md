To create a new project make sure you have run:<br>
`````npm install -g @angular/cli`````

then type <br>
`````ng new <APP_NAME_WITHOUT_SPACES>`````

Followed instructions here: 
https://stackoverflow.com/questions/41834019/angular2-with-haml<br>
`````ng eject````` <br>
You should get the following message
========================================================================================== <br>
Ejection was successful. <br>
 <br>
To run your builds, you now need to do the following commands: <br>
   - "npm run build" to build. <br>
   - "npm run test" to run unit tests. <br>
   - "npm start" to serve the app using webpack-dev-server. <br>
   - "npm run e2e" to run protractor. <br>
 <br>
Running the equivalent CLI commands will result in an error. <br>
 <br>
========================================================================================== <br>
Some packages were added. Please run "npm install". <br>
run <br>
`````npm install`````
^^^^ to allow access to webpack.config.js

`````npm install haml-haml-loader --save-dev`````

Then under your module rules in the webpack.config.js file add the following rule:

`````
module: {
  rules: [
    ...
    {
      test: /\.haml$/,
      loaders: ['haml-haml-loader']
    },
    ... 
`````

Then set templateUrl in app.component.ts to <br>
`````templateUrl: './app.component.haml',`````

Convert app.component.html to haml, remember to change the file extension.<br>
Keep in mind that this converter will throw errors when you use the syntax {:symbol => “value”}
Instead use either {symbol: “value”} or {“string” => “value”}. 
The tab error handling is relaxed with this haml precompiled because you can also write html directly into the haml page.

To test that your project builds and you have something there type<br>
`````npm start`````
