
***
# Software Requirements Specification for DhakaMetro App
## Prepared by
**Liton Chandro(365)** <br>
**Ahnaf Wasif(366)** <br>
**Md. Sagor Islam(372)** <br>
**Ashraful(385)** <br>
**Md. Sakil Ahmed(390)**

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
[Requirements Specification layout](https://www.overleaf.com/latex/templates/cse327-requirements-specification-layout/cdkgpvhbcnmv)
# Chapter 02 
## Overall Description
### 2.1 Product Perspective
### 2.2 Product Functions
### 2.3 User Classes and Characteristics
### 2.4 Operating Environment
### 2.5 User Documentation
### 2.6 Assumptions and Dependencies

# Chapter 03
## External Interface Requirements
### 3.1 User Interfaces
### 3.2 Hardware Interfaces
### 3.3 Software Interfaces
### 3.4 Communications Interfaces
# Chapter 04
## System Features
### 1. Route for Min Distance or Time
This feature allows users to find the fastest or shortest route from their current location to their destination station.
The app will calculate the distance and time for each possible route, taking into account real-time traffic and train schedules.
Users can specify their preferred mode of travel (e.g., fastest, shortest, least number of transfers).

### 2. Route for Min cost 
This feature helps users find the cheapest way to travel between two stations.
The app will consider different ticket options and fare combinations to find the most cost-effective route.
Users can see the breakdown of costs for each leg of the journey.
### 3. View Metro
This feature allows users to see real-time information about specific trains on the Dhaka Metro Rail system.
Users can track the location of trains, view their current status (e.g., delayed, cancelled), and see the next few stations on the route.
This feature can help users plan their journeys and avoid delays.
### 4. View Station
This feature provides users with detailed information about each station on the Dhaka Metro Rail system. 
Users can view station facilities (e.g., restrooms, elevators, escalators, parking), accessibility features, nearby landmarks, and reviews from other users.
The app can also display real-time information on platform assignments, train arrival times, and service disruptions.
### 5. Buy Ticket
This feature allows users to purchase tickets for their journeys directly from the app.
Users can choose from various ticket options (e.g., single journey, daily pass, monthly pass) and pay using different payment methods (e.g., credit card, debit card, mobile wallet).
The app can also store purchased tickets electronically for easy access on the day of travel.
### 6. Login
This feature allows users to create an account and access additional features and functionalities within the app.
Registered users can save their favorite routes, purchase tickets more easily, access their travel history, and receive personalized notifications.
Login also enables users to submit reviews and feedback about stations, metros, and other aspects of the service.
### 7. Register
This feature allows new users to create an account and start using the Dhaka Metro Rail app.
Users can register using their email address or social media accounts.
The registration process collects basic information about the user, which can be used to personalize their experience and provide relevant updates and recommendations.
### 8. Emergency Stop
This safety feature allows passengers to report emergencies directly from the app.
Users can activate the emergency stop by tapping a button on the app interface.
This will send an alert to the metro control center with the user's location and details of the emergency.
### 9. In Danger
This feature provides additional safety and security for female passengers and passengers with disabilities.
Users can activate the "In Danger" feature if they feel threatened or unsafe on the train or station.
This will send an emergency alert to the metro control center with the user's location and a description of the situation.
Security personnel will be dispatched to assist the user immediately.
### 10. Search Friend 
This feature helps users locate their friends or family members who are also using the Dhaka Metro Rail app.
Users can search for friends by their name or phone number.
This feature can help users meet up with friends at their destination station or arrange to travel together.
These system features are designed to enhance the user experience and make navigating the Dhaka Metro Rail system more efficient, convenient, and safe.

# Chapter 05
## Other non-functional Requirements
### 5.1 Performance Requirements
### 5.2 Safety Requirements
### 5.3 Security Requirements
### 5.4 Software Quality Attributes
### 5.5 Business Rule
# Chapter 06
## Other Requirements
# Appendices
## Glossary
## Analysis Model
## To be Determined