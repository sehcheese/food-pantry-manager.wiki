# Database Design

## Overview
Food Pantry Manager is set up with a MySQL database to store information about clients, the households of clients, and appointments. The schema and tables are set up with a create script, `CreateDatabaseSQL.sql` found in the root directory of the repository. Interfacing with the database is handled by a JDBC driver.

## Client Table
The `client` table is the foundational table. It has these columns:
* `client_id` (int(5), primary key)
* `first_name` (varchar(45))
* `last_name` (varchar(45))
* `ssn` (varchar(11))
* `address` (varchar(45))
* `city` (varchar(45))
* `gender` (varchar(45))
* `birthday` (date)
* `telephone` (varchar(45))
* `notes` (tinytext)
* `valid_as_of` (ON UPDATE CURRENT TIMESTAMP)

## Household Table
The `household` table is designed to store information about the members of a client's household. It has these columns:
* `household_member_id` (int(11), primary key)
* `client_id` (int(11), roreign key to `client.client_id`)
* `name` (varchar(45))
* `birthday` (date)
* `gender` (varchar(45))
* `relationship` (varchar(45))
Updates and deletes of clients in the client table are cascaded to the household table.

## Appointment Table
The `appointment` table stores information about clients' appointments at the food pantry. It has these columns:
* `appointment_id` (int(11), primary key)
* `client_id` (int(11), foreign key to `client.client_id`)
* `date` (datetime)
* `pounds` (int(11))
Updates and deletes of clients leave records in this table intact so that poundage calculations are accurate. In the case of a deleted client, `appointment.client_id` is set to `NULL`.