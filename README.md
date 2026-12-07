Digital Document Management System (DDMS)

An open-source Digital Document Management System that helps citizens of Sierra Leone register, manage, view, and retrieve important personal document information, such as birth certificates, marriage certificates, national ID cards, passports, visas, and driver's licenses.

Problem Statement

Many people in Sierra Leone struggle to register, manage, and retrieve important personal documents. Document-related offices are often concentrated in urban areas, so people in rural communities may have to travel long distances to access these services. These documents are essential for education, employment, healthcare, banking, travel, and access to government services, and difficulties managing them cause delays and inconvenience.

Proposed Solution

The DDMS provides a simple, structured way for users to create an account, log in, register documents, view their documents, and retrieve document information. It improves the organization of personal records and makes them easier to access, especially for people in underserved communities.

Features
User account creation (Sign Up)
Login with username and password
Document registration
Viewing of registered documents
Document information retrieval
Input validation for invalid menu choices
Helpful messages for success and failure cases
How the System Works
The user sees the Main Menu and chooses to Log in (1) or Sign up (2).
Invalid choices are rejected, and the user is asked to enter 1 or 2 again.
Sign Up: the user enters a username and password, and the account is saved. The user can then return to the main menu or go straight to login.
Login: the system checks the entered credentials against stored accounts. If valid, the user sees a welcome message and the Welcome Document Screen. If invalid, the user can try again or sign up for a new account.
From the Welcome Document Screen, the user can enter 1 to register a document, 2 to view their documents, or 0 to log out and return to the main menu.
Functional Modules
Main Menu: entry point where users choose to log in or sign up
Sign Up: creates a new user account
Login: authenticates existing users
Welcome Screen: gives logged-in users access to document services
Register Document: lets users register a document
View Documents: displays a user's registered documents
Retrieve Document: retrieves detailed information about a document
Data Structures

The pseudocode uses arrays to store data in memory:

userNameList (size 50): stores usernames
userPasswordList (size 50): stores passwords
documentOwnerList (size 100): stores the owner of each document
documentNameList (size 100): stores document names
documentDetailList (size 100): stores document details

The counters userCount and documentCount track how many users and documents have been stored.

Expected Outputs
Registration successful messages
Login confirmation and welcome messages
Document lists and document details
Document retrieval information
Validation messages for invalid inputs
Project Status

This project is currently at the design stage. The Flowgorithm pseudocode and flowcharts cover the Main Menu, Sign Up, and Login modules. The following parts are still being developed:

Register Document module
View Documents module
Retrieve Document module
Secure password handling (passwords are currently stored as plain text in the design)
Persistent storage (data currently lives only in memory)
SDG Alignment

This project supports Sustainable Development Goal 16: Peace, Justice and Strong Institutions, by improving access to important personal records and promoting efficient document management services.

Open Source and Digital Public Good

The DDMS is open source: its documentation, pseudocode, algorithms, and flowcharts are available here so that students, developers, and organizations can study, improve, and adapt them freely. It has the potential to become a Digital Public Good because it promotes accessibility, openness, transparency, and public benefit.

Tools Used
Flowgorithm for flowcharts and pseudocode
GitHub for version control and documentation
Contributing

Contributions, suggestions, and improvements are welcome. To contribute:

Fork this repository
Create a new branch for your changes
Commit your changes with a clear message
Open a pull request
License

MIT Open source license
