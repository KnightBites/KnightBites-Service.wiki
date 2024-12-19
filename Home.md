# KnightBites Service Wiki

Here are a few general notes for developers about the relationship between the service and the client:

- The service is in charge of censoring uncouth words in a user's comments before that comment is stored in the database.
- The client is responsible for hashing passwords *before* the password is sent to the service.

Available endpoints can be explored [[here|Endpoints]].