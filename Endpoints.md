Here is outlined the various endpoints available on this service, and what each will be expecting in the payload, if applicable.

| Command | Path | Description | Payload Structure |
| ------ | --------------------- | ----------------------------------- | ------------------ |
| GET    | /dish                 | Read information for all dishes                     | N/A
| GET    | /dish/:id             | Read information of dish with given id             | N/A
| POST   | /user                 | Create a new user                     | <ul><li>email: str</li> <li>username: str</li> <li>password: str</li> <li>vegan: bool</li> <li>vegetarian: bool</li> <li>halal: bool</li></ul>
| POST   | /user/validate        | Validate a user login. Returns a JSON with a `valid` boolean field.                 | <ul><li>username: str</li> <li>password: str</li></ul>
| PUT    | /user/:id             | Update the user with the given id           | <ul><li>email: str</li> <li>username: str</li> <li>(optional)password: str</li> <li>restrictions: object<ul><li>vegan: bool</li> <li>vegetarian: bool</li> <li>halal: bool</li></ul></li></ul>
| DELETE | /user/:id             | Delete the user with the given id           | N/A
| GET    | /user/:id             | Read the information of the user with the given id             | N/A
| GET    | /rating/:dishid       | Read a user rating with given dish id      | N/A
| PUT    | /rating/:dishid       | Update a user rating with given dish id    | <ul><li>userrating: number</li> <li>usercomment: str</li> <li>userid: number</li></ul>
| POST   | /rating               | Create a new rating                 | <ul><li>userid: number</li> <li>foodid: number</li> <li>userrating: number</li> <li>usercomment: str</li></ul>
| GET    | /uppercrust           | Get all Uppercrust ingredient data  | N/A
| POST   | /uppercrust           | Put a new sandwich in the database    | <ul><li>creator: str</li> <li>sandwichname: str</li> <li>comment: str</li> <li>sammy(short for sandwich): JSON string</li> </ul>
| GET    | /uppercrust-creations | Get all Uppercrust creations        | N/A
| GET    | /prayer               | Get a random prayer                   | N/A