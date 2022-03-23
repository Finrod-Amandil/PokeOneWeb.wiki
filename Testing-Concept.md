# Unit Tests
_Unit tests are automated tests, which execute only a single method in a single class._
Unit tests are being written for all C#- and TypeScript-Classes which are newly created during the project, or existing classes that are subject to major classes. Classes which existed before the start of the project are being covered with unit tests by the project owner.

**Exempt** from unit tests are
* Generated code (i.e. migrations and database snapshots)
* POCOs (Plain old CLR objects which only contain properties)
* Classes which are created solely to decouple dependencies for better testability of the dependant class (May be covered in integration tests).

# Integration Tests
_Integration tests are automated tests, which test the cooperation of multiple classes._
Integration tests will be written to ensure that data operations which span across multiple classes work as intended from the point where the data enters the system up until the point where the data is again written to a permanent storage or out-facing API.

# System Tests
_System tests are automated tests, which span across the Front- and Backend and cover the communication between UI, interfaces, databases and static files._
System tests will be written to verify the correct behaviour of the major parts of the application, namely Frontend, Backend and Database (or similar data storage).

# UI Tests
_UI tests are automated tests that verify the behaviour of the user interface by interacting with the user controls._
UI tests will be written to verify that user controls which trigger operations in the code-behind, whose result is then again show in the UI, work as intended. For UI-Tests, the backend will be mocked and static data is provided.