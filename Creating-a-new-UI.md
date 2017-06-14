To create a new project make sure you have run:
`npm install -g @angular/cli`

then type 
`ng new <APP_NAME_WITHOUT_SPACES>`

Followed instructions here:
https://stackoverflow.com/questions/41834019/angular2-with-haml
`ng eject`
^^^^ to allow access to webpack.config.js

npm install haml-haml-loader --save-dev

Then under your module rules in the webpack.config.js file add the following rule:

`module: {`
  `rules: [`
    `...`
    `{`
      `test: /\.haml$/, `
      `loaders: ['haml-haml-loader']`
    `},`
    `...`

Then set templateUrl in app.component.ts to 
`templateUrl: './app.component.haml',`

convert app.component.html to haml, remember to change the file extension.
Keep in mind that this converter will throw errors when you use the syntax {:symbol => “value”}
Instead use either {symbol: “value”} or {“string” => “value”}. 
The tab error handling is relaxed with this haml precompiled because you can also write html directly into the haml page.

To test that your project builds and you have something there type
`npm start`
