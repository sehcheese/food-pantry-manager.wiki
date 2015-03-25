## Overview
This package is a collection of classes that serve as general utilities for the project. Each class is distinct, and so will be described individually.

## Backup
This multithreaded class handles backing up data from the database, both locally and remotely on DropBox. The user is prompted for an encryption password to encrypt the data (which could theoretically be different each time), and then the data is gathered, encrypted, saved, and uploaded table by table.

## Configuration
This class has a static initializer that loads the configuration file. Settings present in this file are then applied to `public static` (some of which are `final`) configuration variables that can be easily accessed as in this example: `setTitle(Configuration.APP_NAME);`.

## Logger
This class has a single `static` method that is used to log errors and exceptions. This custom error logger writes the error or exception stack trace out to a file on the local disk. It will not handle errors or exceptions that it generates itself, in order to avoid an endless loop.

## Utilities
This class contains a collection of generally unrelated static methods. Among these are `setIcon`, `centerOnScreen`, `translateToReadableDate`, and some methods dealing with establishing a connection to and uploading to DropBox.