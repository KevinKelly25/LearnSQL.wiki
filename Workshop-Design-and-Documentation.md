## Introduction
The Workshop provides the ability for users to write queries and run them against schemas which they have access to. The database will send its response back to the user in a tabular format where applicable.

## Using the UI
The user interface is comprised of two `textarea` sections, a command history log on top and the query composer on the bottom. The user can select the language based on the type of request they intend to send to their class's database. The `SQL` button is assumed by default and should be used when sending most DDL, DML, DCL and TCL queries. The `PL/pgSQL` button must be selected if the input from the user utilizes procedural extensions, so it is parsed correctly. As expected, this option must be selected when writing functions and triggers. The user should be able to write multiple queries in the query composer `textarea` and they will be individually executed in order.

Results from the database are parsed using JavaScript and are formatted into tables which closely resembles the user interface `psql` provides. Since `textarea` elements do not interpolate HTML, an algorithmic approach was used to parse the associative array of results.

#### Other UI Notes
This section of the web application has been extensively tested using the three most popular browsers due to the non-standard treatment of the `textarea` tag and related CSS. It should be noted that `textarea` sections are resizable on Mozilla FireFox and Google Chrome, but not Microsoft Edge. Besides this, all three browsers behave in the same manner on this page. 

Additionally, when using Edge, only version `44.17763.1.0` included with Windows 10 v1809, works as intended. Edge `42.17134.1.0` included with Windows 10 v1803, does not wrap the text correctly in the command history. This concern is of low significance since the newer version of Edge does not exhibit this behavior.

In order to keep the command history `textarea` automatically scrolled to the most recent results, the [angularjs-scroll-glue](https://github.com/Luegg/angularjs-scroll-glue) module is used.

## Security
Every query and request sent to the database using the Workshop is executed under the identity of the web user logged in. `SET ROLE` is called upon execution instead of `SET AUTHORIZATION` since it is not the case that the end user initiated the connection, from a server-side programmatic standpoint. Malicious intent to gain unauthorized access to other schemas has been tested, by attempting to `SET ROLE` back to `postgres`. As intended, the user is unable to make this change since the `current_user` variable is set to the user's login name every time the `Run Code` button is clicked.

While reasonable attempts to safeguard against security concerns have been made, they are by no means comprehensive. In the future, we will consider some objects which are accessible to users, but in the interest of security, should not be allowed to view. For example, students should be restricted to view the `pg_database` table, as its information can be used to exploit an issue mentioned in a comment on PR #[99](https://github.com/KevinKelly25/LearnSQL/pull/99). Other tables to evaluate would be `information_schema` and `pg_catalog`.

## Conclusion
This interface is robust enough for beginner to mid-level knowledge students to actively learn SQL and database interaction in the context of a class or team.