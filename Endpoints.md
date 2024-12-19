Here is outlined the various endpoints available on this service, and what each will be expecting in the payload, if applicable.

| Command | Path | Description | Payload Structure |
| ------ | --------------------- | ----------------------------------- | ------------------ |
| GET    | /dish                 | read all dishes                     | N/A
| GET    | /dish/:id             | read dish with given id             | N/A
| POST   | /user                 | create new user                     | <ul><li>email: str</li> <li>username: str</li> <li>password: str</li> <li>vegan: bool</li> <li>vegetarian: bool</li> <li>halal: bool</li></ul>
| POST   | /user/validate        | validate user login                 | <ul><li>username: str</li> <li>password: str</li></ul>
| PUT    | /user/:id             | update user with given id           | <ul><li>email: str</li> <li>username: str</li> <li>(optional)password: str</li> <li>restrictions: object<ul><li>vegan: bool</li> <li>vegetarian: bool</li> <li>halal: bool</li></ul></li></ul>
| DELETE | /user/:id             | delete user with given id           | N/A
| GET    | /user/:id             | read user with given id             | N/A
| GET    | /rating/:dishid       | read rating with given dish id      | N/A
| PUT    | /rating/:dishid       | update rating with given dish id    | <ul><li>userrating: number</li> <li>usercomment: str</li> <li>userid: number</li></ul>
| POST   | /rating               | create a new rating                 | <ul><li>userid: number</li> <li>foodid: number</li> <li>userrating: number</li> <li>usercomment: str</li></ul>
| GET    | /uppercrust           | get all Uppercrust ingredient data  | N/A
| POST   | /uppercrust           | put new sandwich in the database    | <ul><li>creator: str</li> <li>sandwichname: str</li> <li>comment: str</li> <li>sammy(short for sandwich): JSON string</li> </ul>
| GET    | /uppercrust-creations | get all Uppercurst creations        | N/A
| GET    | /prayer               | get random prayer                   | N/A