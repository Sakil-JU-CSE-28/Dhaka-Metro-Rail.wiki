
***
# Software Requirements Specification for DhakaMetro App
## Prepared by
**Md. Sakil Ahmed(390)** <br>
**Liton Chandro(365)** <br>
**Ahnaf Wasif(366)** <br>
**Md. Sagor Islam(372)** <br>
**Ashraful(385)** 

# Chapter - 01
## Introduction
The Dhaka Metro Rail App serves as a comprehensive and user-friendly solution 
designed to enhance the experience of commuters using the Dhaka Metro Rail system.
This System Requirements Specification (SRS) outlines the key features, functionalities,
and technical requirements of the Dhaka Metro Rail App to ensure a seamless and efficient 
application that meets the needs of its users.

### 1.1 Purpose
The purpose of the Dhaka Metro Rail App is to provide commuters with a convenient and reliable tool for accessing real-time information about the metro rail system in Dhaka. The app aims to improve the overall commuting experience by offering features such as route planning, live updates, ticketing, and other essential functionalities
### 1.2 Document Conventions
The documentation for the Dhaka Metro Rail adheres to a set of conventions to ensure clarity, consistency, and ease of understanding for all stakeholders involved in the project. These conventions cover various aspects, including formatting, naming, version control, graphical elements, and language style. Headings and subheadings follow a standardized structure, utilizing Title Case for major headings and Sentence case for subheadings. Font styles such as bold and italics are employed to emphasize key points and highlight specific terms or concepts. Naming conventions, both for variables in the source code and file/directory names, adhere to standardized practices like camelCase and the use of hyphens for improved readability. The document includes a clear version control section indicating the document version and date, along with a revision history for tracking changes. Graphical elements, such as flowcharts and diagrams, follow standardized symbols and labeling for enhanced comprehension. The language style is consistent, using present tense for describing functionalities and past tense for documenting completed actions. Coding standards are outlined for developers, ensuring uniformity in the implementation of the Dhaka Metro Rail App. These conventions collectively contribute to a well-organized and accessible documentation framework, facilitating collaboration, maintenance, and a comprehensive understanding of the Dhaka Metro Rail project.
### 1.3 Intended Audience and Reading Suggestions
The Dhaka Metro Rail App is designed to cater to a diverse audience with varying needs. The primary users include daily commuters relying on the metro service, occasional riders seeking real-time information, tourists exploring Dhaka, and local residents interested in convenient transportation. Families, groups, and individuals with accessibility requirements also form a significant part of the user base. System administrators, app developers, and government officials involved in transportation oversight will find the app valuable for different reasons. Stakeholders, investors, sponsors, and media personnel are also part of the intended audience, contributing to the overall success and visibility of the metro system. For users, the app offers features like real-time schedules, route planning, and ticketing. Developers will find value in understanding the coding standards and technical requirements outlined in the documentation. Government officials can gain insights into how the app enhances public transportation, while stakeholders and media can use the app for informed reporting. Whether you are a daily commuter or an administrator overseeing the system, the documentation provides comprehensive information to facilitate a positive experience and efficient use of the Dhaka Metro Rail App.
### 1.4 Product Scop
The product scope for the Dhaka Metro Rail encompasses a comprehensive suite of features and functionalities aimed at providing a seamless and efficient commuting experience for the residents and visitors of Dhaka. The primary focus is on developing a user-friendly mobile application that offers real-time information about the metro system, including live train schedules, route planning, and station details. The app will integrate a secure and convenient ticketing system, allowing users to make cashless transactions for metro rides. Not only does it cater to the needs of regular commuters, but it also addresses the requirements of occasional riders, tourists, and individuals with accessibility needs. The product scope extends to system administrators responsible for managing and maintaining the metro system, ensuring that the app seamlessly integrates with the overall transportation infrastructure. In addition, the app aims to enhance communication by providing timely notifications and alerts to users, keeping them informed about service updates, delays, and other relevant information. Overall, the product scope for the Dhaka Metro Rail is designed to create a holistic solution that improves accessibility, efficiency, and the overall quality of the metro commuting experience in Dhaka.
### 1.5 References
This document is inspired by class materials that are provided for this project <br>
* [Requirements Specification layout](https://www.overleaf.com/latex/templates/cse327-requirements-specification-layout/cdkgpvhbcnmv)

# Chapter 02 
## Overall Description

### 2.1 Product Perspective
DhakaMetro App is a standalone product designed exclusively for the Dhaka metro system.

### 2.2 Product Functions
* Route for min dis/time from source station to destination station.
* Route for minimum cost from source station to destination station
* View Station ( user can review the station)
* View Metro ( user can review the metro)
* Buy Ticket
* Login
* Register
* Emergency stop
* In Danger( for females and disabilities)
* Search friend

### 2.3 User Classes and Characteristics
### 2.3.1 Regular Commuter Class
### Characteristics : 
* Frequency of Use: Daily or regularly.
*  Technical Expertise: Moderate.
*  Security Level: Standard.
### Implementation Considerations : 
* Implement features like route optimization, ticket purchase, and station/metro reviews accessible for daily use.
* Provide user-friendly interfaces for easy navigation.

### 2.3.2 Occasional Traveler Class
### Characteristics : 
* Frequency of Use: Occasionally.
* Technical Expertise: Basic.
* Security Level: Standard.
### Implementation Considerations : 
* Simplify the user interface for easy understanding.
* Provide onboarding guides for occasional users.

### 2.3.3 Admin Personnel Class
### Characteristics : 
* Frequency of Use: Moderate.
* Technical Expertise: Advanced.
* Security Level: High.
### Implementation Considerations : 
* Implement moderation features for reviews.
* Enhance security measures for admin access.

### 2.3.4 Authenticated User Class
### Characteristics : 
* Frequency of Use: Depends on the user type (regular, occasional, or
admin).
* Technical Expertise: Varies based on user type.
* Security Level: Standard to High.
### Implementation Considerations : 
* Implement a secure authentication mechanism.
* Store and transmit user data securely.

### 2.3.5  Emergency User Class
### Characteristics : 
* Frequency of Use: In emergency situations
* Technical Expertise: Basic to Advanced.
* Security Level: High.
### Implementation Considerations : 
* Implement a quick and accessible emergency stop option.
* Include an ”In Danger” button for immediate assistance.

### 2.3.6  Social User Class
### Characteristics : 
* Frequency of Use: Socially active.
* Technical Expertise: Moderate.
* Security Level:  Standard.
### Implementation Considerations : 
* Implement features like friend search and communication between friends.
* Allow users to set privacy preferences for friend searches.

### 2.4 Operating Environment
DhakaMetro App operates on Android, requiring GPS and internet connectivity.

### 2.5 Design and Implementation Constraints
The app must comply with metro safety regulations. 
It will use a secure payment gateway for ticket purchases.

### 2.6 User Documentation
User documentation will include in-app guides and online FAQs.
### 2.7 Assumptions and Dependencies

Assumes availability of real-time metro data and all stations are operational. 
Dependency on a secure third-party payment gateway.

# Chapter 03

## External Interface Requirements

### 3.1 User Interfaces
* Intuitive selection screens
*  Review submission forms
*  Secure login and registration screens
### 3.2 Hardware Interfaces
Compatible with GPS-enabled smartphones.
### 3.3 Software Interfaces
Integrates with metro database for real-time updates
### 3.4 Communications Interfaces
Uses secure HTTPS for communication. Sends emergency alerts via SMS or Phone Call.

# Chapter 04
## System Features

### 4.1 Route Optimization
### 4.1.1 Description and Priority
Optimizes travel routes for time and cost. High priority
### 4.1.2 Stimulus/Response Sequences
* User selects source and destination.
*  App calculates the optimized route based on real-time metro data.
*  User views alternative routes with estimated time and cost.
*  User confirms the selected route.
### 4.1.3 Functional Requirements
REQ-1: The app must access real-time metro data, including train schedules,
delays, and station capacities. <br>

REQ-2: The optimization algorithm must consider both time and cost factors,
prioritizing the quickest and most cost-effective routes.

### 4.2 Station and Metro Reviews
### 4.2.1 Description and Priority
Allows users to review stations and metro services. Medium priority
### 4.2.2 Stimulus/Response Sequences
* User selects a station or metro for review.
* App displays existing reviews and ratings.
* User submits a new review with an optional rating.
* Admin moderates the review before publication.
### 4.2.3 Functional Requirements
REQ-1: Users can submit reviews with optional ratings.<br>
REQ-2: Reviews should include text comments.<br>
REQ-3: Admins can moderate and remove inappropriate content.<br>
REQ-4: The app should display the average rating for each station and metro.<br>

### 4.3 Ticket Purchase
### 4.3.1 Description and Priority
Facilitates the purchase of metro tickets within the app. High priority
### 4.3.2 Stimulus/Response Sequences
*  User selects the desired journey.
* App calculates ticket cost.
* User provides payment details.
* App processes the payment.
* User receives a digital ticket in the app.
### 4.3.3 Functional Requirements

REQ-1: The app must integrate with a secure payment gateway.<br>
REQ-2: Users should receive digital tickets with QR codes.<br>
REQ-3: The app should provide a receipt for each transaction.<br>

### 4.4 User Authentication (Login/Register)
### 4.4.1 Description and Priority
Securely authenticates users for personalized experiences. Medium priority.
### 4.4.2 Stimulus/Response Sequences
*  User selects login or registration.
* User provides credentials or registers with personal information.
* App verifies credentials or registers new users.
* Authenticated users gain access to personalized features.
### 4.4.3 Functional Requirements

REQ-1: User data must be securely stored and transmitted.<br>
REQ-2: Users can recover passwords through email verification.<br>
REQ-3: Authenticated users gain access to personalized features.<br>

### 4.5 Emergency Stop and In-Danger Alerts
### 4.5.1 Description and Priority
Provides a quick and accessible emergency stop option. High priority.
### 4.5.2 Stimulus/Response Sequences
*   User activates emergency stop.
* App immediately notifies metro authorities.
* Authorities confirm and initiate an emergency stop.
### 4.5.3 Functional Requirements

REQ-1: The emergency stop feature must respond within 2 seconds. <br>
REQ-2: The app should include an ”In Danger” button for immediate assistance.<br>

### 4.6 Friend Search
### 4.5.1 Description and Priority
Facilitates social connections among metro users. Low priority.
### 4.5.2 Stimulus/Response Sequences
*  User initiates a friend search.
* App displays nearby users open to connection.
* Users can send or accept friend requests.
### 4.5.3 Functional Requirements

REQ-1: Users can set privacy preferences for friend searches.<br>
REQ-2: The app should facilitate communication between friends.<br>


# Chapter 05
## Other non-functional Requirements
### 5.1 Performance Requirements
The app must load route information within 5 seconds.
### 5.2 Safety Requirements
The emergency stop feature must respond within 2 seconds.
### 5.3 Security Requirements
User data must be encrypted during transmission.
### 5.4 Software Quality Attributes
Usability is prioritized over complexity.
### 5.5 Business Rule
Admins can moderate and remove inappropriate content.
# Chapter 06
## Other Requirements
* Database should be backed up daily.
* Internationalization support for future expansion.
# Appendices
## Glossary
* Metro: Subway or underground railway system
* GPS: Global Positioning System
## Analysis Model
 * Use Case Diagram
*  Sequence Diagram
*  Flow Diagram
*  Class Diagram
## To be Determined
TBD items are tracked and updated throughout the development process.