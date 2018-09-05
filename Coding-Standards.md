### Coding Standards
We try our best to use and enforce the Airbnb style guide so that all of our code is formatted the same. To better enforce this styling we have installed and use ESLint in combination with Airbnb's extension to it `eslint-config-airbnb`. 

In order to ensure quality we use ESLint while reviewing. To do this we use the command: `npm run pretest`. This test will inform the developer of any errors in syntax. It can also be used with the command `--fix` to automatically fix some issues like so: `./node_modules/.bin/eslint ./server/db/ldb.js --fix`

Overall this catches many issues but also forces collaborative styling between the whole team. Reducing the work of maintaining in the future.

The Airbnb style guide for JavaScript can be found here: https://github.com/airbnb/javascript

We have chosen to implement the following custom rules:
```
    "rules": {
        "no-multiple-empty-lines": [1,{"max":3}],
        "no-unused-vars": ["error", { "argsIgnorePattern": "next", "argsIgnorePattern": "req" }],
        "linebreak-style": 0,
      },
```

1) no-multiple-empty-lines: is set at default to 2 allowing only 2 empty line. However, for better readability we have increased this to 3 empty spaces.
2) no-unused-vars: two variables were added to be ignored for the rule `no-unused-vars` . This rule displays errors if there is a variable that is unused in a function. However, these exceptions were added because even though they may be unused they are required by many processes in node.js. 
3) linebreak-style: Since our project team is using windows computers and by default CRLF we have to decided to ignore this rule and come back at a later date to review if this change is appropriate.