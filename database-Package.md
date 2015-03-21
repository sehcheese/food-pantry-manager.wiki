## Overview
The database package houses classes responsible for interacting with and modeling the relational database.

## Database Connection Class
`DatabaseConnection.java` is a utility class with static methods for logging in and out of the database, as well as supplying the connection to the database.

## Database Model Classes
`Appointment.java`, `Client.java`, and `Household.java` model their respective tables in the database. These classes give the rest of the program a way to deal with information from the database. For example, displaying information about a client comes by querying the database for a client, constructing a `Client` object with the returned record, and then using fields from that object to display information. Likewise, adding a client could be done by populating the fields of a new `Client` object and passing that object to the appropriate insert method. In summary, these database model classes model a record from a table in the database as a Java object. These classes can be constructed using setters or the `ResultSet` from a database operation class (see below). They also contain methods to serialize the object as a SQL `INSERT` statement, used for backing up the information in the database.

## Database Operations Classes
`Inserts.java`, `Queries.java`, and `Updates.java` are utility classes which perform database operations. Methods in these classes prepare and execute SQL statements and return the corresponding values. Methods in these classes are responsible for interfacing with the database and returning the appropriate database model classes containing the resulting information (see above).