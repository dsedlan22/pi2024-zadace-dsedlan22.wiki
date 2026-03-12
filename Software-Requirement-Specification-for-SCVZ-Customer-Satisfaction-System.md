# 1. INTRODUCTION

## 1.1 Purpose

The primary purpose of this Software Requirements Specification (SRS) document is to provide a detailed description of the functionalities, system constraints, and interaction mechanisms of the SCVZ student restaurant customer satisfaction system. This document aims to establish a clear and mutual understanding between all stakeholders regarding the software's specifications and requirements. It serves as a reference point for the development team to design, develop, and test the system, ensuring that the final product aligns with the user and business requirements.

This software requirement specification is intended for:

- **Project managers** to facilitate project planning, milestone creation, and resource allocation, ensuring that the development process aligns with the project objectives and timelines.
- **Developers and designers** to understand the functional and non-functional requirements of the system, enabling them to create a system architecture and design that meets the specified criteria.
- **Quality assurance testers** to devise test plans and cases based on the requirements specified in this document, ensuring that all functionalities are verified and validated against the defined criteria.
- **Stakeholders (SCVZ Management and Staff)** to review and approve the system requirements, ensuring that the system meets the restaurant's operational needs and enhances customer satisfaction.
- **End-Users (Students)** although not directly involved in the development process, understanding the system's intended features and benefits can provide insights into how it will improve their dining experience at the SCVZ student restaurant.

## 1.2 Extent

The "e-Menza" system addresses the vital domain of enhancing the dining experience within the SCVZ student restaurant by systematically collecting and analyzing student feedback on meals and service quality. Designed to function seamlessly within the SCVZ student restaurant's environment, "e-Menza" engages students through a user-friendly application. This application facilitates the submission of meal reviews and the placing of à la carte orders while providing restaurant staff with robust tools for feedback management and operational insights.

As a completely new solution, "e-Menza" is developed to transition from traditional, manual methods of gathering customer feedback, which are often inefficient and fragmented, to an integrated digital approach. This approach enables real-time feedback collection, order management, and rewards incentivization. Such a transition marks a move towards a more responsive and data-driven strategy in managing customer satisfaction and restaurant operations.

**Capabilities of e-Menza include:**

- Enabling students to rate meals on taste and quantity, submit feedback, and place à la carte orders through a dedicated mobile application.
- Empowering restaurant staff to monitor feedback in real-time, manage orders efficiently, and update the menu based on student preferences and feedback.
- Providing management with actionable insights through reporting tools that identify popular dishes, average preparation times, and customer satisfaction levels.

**e-Menza will not:**

- Handle financial transactions directly; it is designed to integrate with existing payment systems for any monetary aspects related to orders.
- Offer real-time communication or chat features between students and the kitchen or service staff.


**Expected Benefits and Improvements with e-Menza:**

- **Enhanced Customer Satisfaction:** Through direct engagement and responsiveness to feedback, leading to improved meal quality and service.
- **Operational Efficiency:** By digitizing the order and feedback processes, reducing wait times and optimizing kitchen operations based on actionable data.
- **Data-Driven Decision Making:** Providing management with valuable insights into customer preferences, enabling informed decisions on menu adjustments and service improvements.
- **Increased Engagement:** The rewards system incentivizes students to actively participate in the feedback process, fostering a community atmosphere and enhancing the dining experience.

## 1.3 Definitions, Acronyms, and Abbreviations

- **e-Menza:** The name of the software solution developed to enhance the dining experience at the SCVZ student restaurant by facilitating meal reviews, à la carte orders, and rewards management.
- **SCVZ (Studentski Centar u Varaždinu):** The Student Center at the Zagreb University of Applied Sciences, the primary context in which the e-Menza system will be deployed.
- **SRS (Software Requirements Specification):** A document that captures the complete software requirements for the system, including both functional and non-functional requirements.
- **UI (User Interface):** The graphical layout of an application. It consists of the buttons users click on, the text they read, the images, sliders, text entry fields, and all the rest of the items the user interacts with.
- **UX (User Experience):** Refers to the overall experience a user has when interacting with the e-Menza application, especially in terms of how easy or pleasing it is to use.
- **API (Application Programming Interface):** A set of protocols, routines, and tools for building software applications, specifying how software components should interact.
- **GDPR (General Data Protection Regulation):** A regulation in EU law on data protection and privacy in the European Union and the European Economic Area, which also addresses the transfer of personal data outside the EU and EEA areas.
- **Feedback:** Comments, observations, or ratings provided by the students/users regarding the quality of meals and services offered at the SCVZ restaurant.
- **Order Management:** The administration of business processes related to orders for goods or services. In the context of e-Menza, it refers to the management of à la carte orders placed by students.
- **Rewards System:** A program within e-Menza designed to incentivize students to submit meal reviews by offering them points that can be redeemed for coupons or discounts.
- **Real-Time Feedback:** Information provided by the users immediately after dining, allowing for quick reaction and adjustments by the restaurant staff.

## 1.4 References

1. **IEEE 830-1998:** "IEEE Recommended Practice for Software Requirements Specifications." A standard providing guidelines for writing high-quality SRS documents. [IEEE Xplore Document](https://ieeexplore.ieee.org/document/720574/definitions#definitions)
2. **General Data Protection Regulation (GDPR):** Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016 on the protection of natural persons with regard to the processing of personal data and on the free movement of such data. [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
3. **SCVZ Official Website:** Provides detailed information about the SCVZ student center, including its services, facilities, and mission. [SCVZ](https://www.scvz.unizg.hr/)
4. **User Interface Design Guidelines:** Apple’s Human Interface Guidelines and Google’s Material Design Guidelines, which were referred to for designing the e-Menza app’s UI and UX.
    - Apple: [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
    - Google: [Material Design](https://material.io/design)

## 1.5 Document Structure

This Software Requirements Specification (SRS) document for the e-Menza system is organized into several main sections, each designed to provide detailed information on various aspects of the system. 

1. **Introduction:** Offers an overview of the document, including its purpose, scope, definitions, acronyms, abbreviations, references, and the structure of the document itself. This section sets the stage for the detailed specifications that follow.
2. **General Description:** Provides a broad description of the e-Menza system, including its background, objectives, and key features. This section discusses the product perspective, product functions, user characteristics, constraints, assumptions, and dependencies.
3. **Functional Requirements:** Details the specific requirements of the e-Menza system. It describes each requirement in depth, including the inputs, processing, outputs, and the interaction between the system and its users. Functional requirements are presented in a structured format for clarity and easy reference.
4. **Non-Functional Requirements:** Outlines the requirements that define the system's quality attributes such as performance, reliability, usability, security, and compliance. This section ensures the system meets not only the functional expectations but also the standards for operational excellence.
5. **Wireframes:** Includes visual representations of user interaction with the e-Menza software through visual wireframe images.


# 2. GENERAL DESCRIPTION

## 2.1 Product Perspective

*e-Menza* is designed to enhance the dining experience at the SCVZ student restaurant by offering an integrated platform for meal reviews, à la carte orders, and reward management. While *e-Menza* operates as a standalone application, it does not exist in isolation. It is intricately linked to a suite of existing systems and technologies within the SCVZ ecosystem, facilitating seamless user interactions and operational efficiency. The systems and technologies include:

- Integration with CARNet AAI@EduHr for User Authentication: A key component of *e-Menza's* functionality is its integration with the CARNet AAI@EduHr system, providing a secure and standardized method for student authentication.
- Payment Processing System: Although *e-Menza* does not directly process payments, it is interconnected with the SCVZ payment processing system for handling transactions related to à la carte orders.
- Feedback and Data Analytics Systems: The software links with advanced data analytics tools, analyzing student feedback in real-time.
- Database Management System (DBMS): At its core, *e-Menza* employs a relational DBMS to manage data including user profiles, orders, menu items, and feedback submissions. This system is crucial for the efficient organization, storage, and retrieval of data, supporting the application’s diverse functionalities.
- Operating System Compatibility: Designed with a broad user base in mind, *e-Menza* is planned to be compatible with major mobile operating systems such as iOS and Android. This ensures that the application is accessible to a wide range of students, regardless of their device preference.
- NFC (Near Field Communication): For added convenience, *e-Menza* uses NFC technology at kiosks within the SCVZ restaurant. This feature allows for quick and easy app access via student iksica cards, streamlining the login process for users.

## 2.2 Product Features

Future users of the *e-Menza* software solution expect the following features from the software:

- User Authentication: Secure login through integration with the CARNet AAI@EduHr system, allowing students to access *e-Menza* using their existing CARNet credentials.
- À La Carte Ordering: Ability for students to place customized meal orders directly through the application.
- Real-Time Feedback Submission: Platform for students to rate meals and provide feedback on their dining experiences.
- Payment Integration: Seamless payment processing for meal orders via integration with SCVZ’s existing payment system.
- Rewards Program: Incentivization of feedback submission through a points-based rewards system.
- Data Analytics Dashboard: Tools for SCVZ management to view and analyze feedback for service improvement.
- Menu Management: Feature for restaurant staff to update and manage the menu based on feedback and meal popularity.
- Order Management for Staff: System for restaurant staff to track and manage student orders.
- Notification System: Automated notifications for order status updates and rewards program information.
- NFC Access at Kiosks: Support for NFC technology to facilitate easy application access at restaurant kiosks.
- Mobile OS Compatibility: Support for major mobile operating systems including iOS and Android to ensure broad accessibility.

## 2.3 User Characteristics

*e-Menza* is designed to cater to the needs of diverse user groups within the SCVZ community, each with distinct roles, technical literacies, and interaction frequencies with the software. Understanding the characteristics of these user groups is essential for tailoring the software solution to meet their specific needs effectively.

- **Students (End-Users):** The primary user base, consisting of the SCVZ student body, is diverse in academic disciplines but unified in their dining needs. Students are expected to have a high level of technical literacy, being adept at using mobile applications and online services. They will likely use *e-Menza* daily for activities such as placing meal orders, submitting dining feedback, and managing reward points. Their permissions are focused on functionalities like menu access, order placement, feedback provision, and rewards viewing.

- **Restaurant Staff (Order and Menu Managers):** This group includes the culinary team and service staff responsible for meal preparation, order fulfillment, and menu adjustments based on customer feedback. With a range of educational backgrounds from culinary arts to hospitality management, their technical literacy is deemed moderate, focused on the operational aspects of *e-Menza*. The staff's use of the software is high, engaging with the system throughout their shifts to track orders and update menu offerings. Their permissions enable them to manage orders and menus directly within the app, ensuring operational efficiency and responsiveness to student preferences.

- **SCVZ Management (Administrators):** This group is characterized by higher educational qualifications in business or hospitality management and significant administrative experience. While their technical literacy varies, they possess the analytical skills necessary to interpret data generated by e-Menza. Their interaction with the software is regular but not as frequent as other users, focusing on strategic oversight through data analytics and feedback summaries. Administrators are granted comprehensive access to the system, including high-level analytics and configuration settings, to facilitate informed decision-making and service improvements.

## 2.4 Constraints

The development of *e-Menza* faces several constraints that must be carefully managed to ensure successful implementation and operation:

- **User Authentication and CARNet Integration:** Seamless access for students using their CARNet credentials is crucial, requiring strict adherence to CARNet's technical specifications.
- **Legal and Regulatory Compliance:** Adherence to GDPR for data protection is paramount, along with compliance with local fiscal laws and educational institution policies.
- **System Integration:** Necessity to work seamlessly with SCVZ’s existing payment and student identification systems introduces constraints related to software compatibility and data synchronization.
- **Hardware and Software Limitations:** The application's performance is contingent on the mobile device's capabilities, necessitating optimization to ensure functionality across a broad range of devices.
- **Security Requirements:** High security and data protection standards to prevent unauthorized access and data breaches are imperative.

## 2.5 Assumptions and dependencies

The development and deployment of e-Menza rest on several key assumptions and dependencies, which raise important questions for consideration:

- **Dependency on CARNet AAI@EduHr Integration:** The successful operation of e-Menza heavily relies on its integration with the CARNet AAI@EduHr system for user authentication. How will ongoing changes and updates to CARNet's infrastructure impact e-Menza's authentication functionality? This dependency highlights the need for a flexible and adaptive approach in e-Menza's development to accommodate any future modifications in CARNet's system that could affect the authentication process.
- **Legislation Changes:** How might future changes in GDPR or other relevant legal frameworks impact e-Menza’s data handling and privacy protections?
- **Payment System Compatibility:** What are the potential obstacles to integrating e-Menza with the existing SCVZ payment processing system, and how can these be overcome?
- **User Adoption and Engagement:** What strategies will be employed to encourage active user engagement with e-Menza, particularly in terms of feedback submission and order placement?
- **Data Analytics Accuracy:** To what extent can we rely on the data analytics tools chosen for e-Menza to provide accurate and actionable insights for menu adjustments and service improvements?
- **Hardware and Network Infrastructure:** Are there any anticipated limitations within the SCVZ’s current hardware and network infrastructure that could affect e-Menza’s functionality, especially regarding NFC-enabled kiosks and mobile device compatibility?
- **Security and Privacy Standards:** How will e-Menza maintain high-security standards to protect user data and privacy, and are there contingencies for adapting to evolving security threats and regulations?


## 2.6 Additional Information

Regarding additional information for Section 2 (General Description) that may not have been covered in other parts of the document, it might be beneficial to consider:

- **User Feedback Loop:** Implementing a continuous feedback loop with its users to adapt and evolve the system based on real user experiences and needs.
- **Accessibility Considerations:** Ensuring *e-Menza* is accessible to all users, including those with disabilities.
- **Scalability Plans:** Designing *e-Menza* to scale with the growth of the SCVZ student population or to accommodate peak usage times.
- **Language and Localization:** Supporting multiple languages or localizations to cater to a diverse student body.
- **Future Integrations:** Outlining potential future integrations with other systems or services that could enhance *e-Menza's* functionality.

Including these additional aspects it can provide a more comprehensive overview of e-Menza's general description, addressing areas that are important for understanding the full scope and potential of the system beyond its immediate functional and non-functional requirements.

# 3. FUNCTIONAL REQUIREMENTS

| **Identifier**    | FR-1        |
|-------------------|-------------|
| **Requirement**   | The system will allow access only to authenticated users through CARNet AAI@EduHr integration. |
| **Explanation**   | e-Menza's integration with CARNet AAI@EduHr ensures that students use a familiar and secure login process, reducing the likelihood of unauthorized access. This integration simplifies the onboarding process by utilizing existing student credentials, thereby streamlining the user experience and facilitating immediate access to the application's features. |
| **Verification**  | Conduct tests to verify that the login process correctly authenticates with CARNet credentials and that invalid login attempts are handled securely and informatively for the user. Ensure that each successful login leads to a personalized user session. |
| **Priority**      | 1           |
| **Source**        | Technical Specifications |

[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/LOGIN%20page.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/LOGIN%20page.jpg)
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Main%20menu.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Main%20menu.jpg)
| **Identifier**    | FR-2        |
|-------------------|-------------|
| **Requirement**   | The system will allow users to select and customize their meal orders from the daily menu. |
| **Explanation**   | One of e-Menza's key features is enabling à la carte meal ordering, allowing students to select and customize their meals according to dietary requirements and personal preferences. This functionality not only enhances user satisfaction by offering flexibility and choice but also aids the kitchen staff in meal preparation and demand forecasting, thereby reducing food waste. |
| **Verification**  | Conduct usability testing with a variety of meal options to ensure the customization process is intuitive and accurate. Ensure customized orders are correctly recorded in the system's database and accurately reflected in the kitchen's order queue. |
| **Priority**      | 1           |
| **Source**        | User Studies |

[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/meal%20ordering%20image.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/meal%20ordering%20image.jpg)

| **Identifier**    | FR-3        |
|-------------------|-------------|
| **Requirement**   | The system will enable students to submit feedback on meals including ratings and textual comments. |
| **Explanation**   | The feedback feature is crucial for collecting direct insights from students regarding their dining experiences. This functionality not only aids in improving meal quality and service based on actual user feedback but also fosters a responsive and engaging dining environment by allowing students to share their opinions and suggestions. |
| **Verification**  | Test the functionality to ensure feedback, including star ratings and textual comments, can be submitted for meals. Verify that this feedback is accurately captured and stored in the system for aggregation and review by SCVZ management. |
| **Priority**      | 2           |
| **Source**        | User Studies, SCVZ Administration |

[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Feedback%20sumbission.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Feedback%20sumbission.jpg)
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Feedback%20Reward%20Page.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Feedback%20Reward%20Page.jpg)

| **Identifier**    | FR-4        |
|-------------------|-------------|
| **Requirement**   | The system will manage a rewards program, tracking user participation and reward eligibility based on feedback submission and meal orders. |
| **Explanation**   | By incentivizing student engagement through a rewards program for meal feedback and orders, the system encourages consistent use and interaction. This feature is designed to enhance user satisfaction and loyalty by providing tangible rewards for active participation, thereby supporting a vibrant and interactive dining community. |
| **Verification**  | Simulate user activities such as submitting feedback and placing orders to ensure the system accurately accrues points. Additionally, test the rewards display and redemption functionality for user-friendliness and accuracy in reflecting earned rewards. |
| **Priority**      | 2           |
| **Source**        | SCVZ Administration |

[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Rewards%20overview.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Rewards%20overview.jpg)

| **Identifier**    | FR-5        |
|-------------------|-------------|
| **Requirement**   | The system will display real-time updates of the menu, including daily specials, availability, and allergen information. |
| **Explanation**   | Providing real-time menu updates is vital for ensuring students have access to the most current and accurate meal information, enhancing their dining experience by enabling informed meal choices. This feature supports the operational efficiency of the dining facility by allowing quick updates and adjustments to the menu. |
| **Verification**  | Test the menu update process from the staff interface to confirm changes are immediately reflected on the user-facing app. This includes verifying the system's performance during peak hours to ensure reliability and accuracy of information. |
| **Priority**      | 2           |
| **Source**        | Technical Specifications |

[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Daily%20menu%20display.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Daily%20menu%20display.jpg)

| **Identifier**    | FR-6        |
|-------------------|-------------|
| **Requirement**   | The system will enable students to view a detailed history of their meal orders, including visual statistics on frequently ordered items and feedback submitted. |
| **Explanation**   | This feature aims to provide students with a personalized and comprehensive overview of their dining habits, preferences, and feedback history, encouraging reflective engagement with their dining choices and the app. |
| **Verification**  | Test the system's ability to accurately compile and present a user's order history, along with associated feedback and statistical analysis of their dining preferences. |
| **Priority**      | 3           |
| **Source**        | User Studies |

[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Order%20history.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Order%20history.jpg)

| **Identifier**    | FR-7        |
|-------------------|-------------|
| **Requirement**   | The system will process meal payments through integration with SCVZ’s existing financial systems. |
| **Explanation**   | Integrating with SCVZ's established payment systems to process meal payments directly within the app simplifies the transaction process for students, enhancing the overall user experience and operational efficiency. |
| **Verification**  | Conduct end-to-end testing to ensure seamless processing of payments within the app, including accurate recording of transactions in SCVZ's financial systems and generation of receipts for users. |
| **Priority**      | 1           |
| **Source**        | Technical Specifications |

[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/payment%20method.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/payment%20method.jpg)

| **Identifier**    | FR-8        |
|-------------------|-------------|
| **Requirement**   | The system will send timely notifications to users regarding order status, rewards updates, and special offers. |
| **Explanation**   | Timely notifications play a critical role in enhancing user engagement and satisfaction by keeping students informed about their order progress, rewards achievements, and any promotional offers, thus fostering a more connected and dynamic user experience. |
| **Verification**  | Ensure the notification system accurately and promptly delivers relevant information to users based on their interactions with the app. |
| **Priority**      | 2           |
| **Source**        | SCVZ Administration, Kitchen Staff |

| **Identifier**    | FR-9        |
|-------------------|-------------|
| **Requirement**   | The system will generate detailed reports on customer feedback and meal popularity for SCVZ management. |
| **Explanation**   | By aggregating and analyzing data on meal ratings, feedback, and order patterns, the system will provide SCVZ management with actionable insights into customer preferences and meal performance. This enables informed decision-making for menu adjustments, marketing strategies, and overall service improvements. |
| **Verification**  | Test the system's ability to automatically generate and deliver comprehensive reports on a scheduled basis and on-demand. These reports should accurately reflect the aggregated feedback and order data in an accessible format for management review. |
| **Priority**      | 2           |
| **Source**        | SCVZ Administration |

[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Detailed%20Report%20View%20for%20SCVZ%20Management.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Detailed%20Report%20View%20for%20SCVZ%20Management.jpg)

## 3.1 Apportioning of Requirements / Dynamics of Request Realization

When planning the development and implementation of the *e-Menza* system, it is critical to strategically prioritize functionalities in order to ensure a successful initial launch while setting the framework for future improvements. The existing functional requirements are divided into two categories: those set for the initial release and those planned for future implementation.

**Initial Release Priorities:**

1. **FR-1 User Authentication via CARNet:** Essential for securing user access and personalization.
2. **FR-2 À La Carte Meal Ordering:** Fundamental for enabling students to place orders according to their preferences.
3. **FR-3 Meal Feedback Submission:** Key for gathering user feedback to improve meal offerings and service quality.
4. **FR-5 Real-Time Menu Updates:** Crucial for providing users with up-to-date menu information.
5. **FR-6 Order and Feedback History Review:** Providing users with the ability to review their order and feedback history offers great value but requires a stable system foundation for comprehensive data tracking and presentation.
6. **FR-7 Payment System Integration:** Necessary for processing meal payments seamlessly within the app.
7. **FR-8 Notifications and Alerts:** Important for keeping users informed about their order status and relevant updates.
8. **FR-9 Generating Detailed Reports:** Generating reports for SCVZ management is critical for long-term strategic planning but can be further enhanced post-launch as more data becomes available.

**Future Implementation:**

1. **FR-4 Rewards Program Management:** While valuable for enhancing user engagement, the integration of a rewards program can be developed after the initial system functionalities are established.

# 4. NONFUNCTIONAL REQUIREMENTS

## 4.1 Software layout

- **NFR-1** - *e-Menza* will use SCVZ's color palette for a visually appealing, student-friendly design. Compliance with branding and user satisfaction will be verified via pilot testing feedback.

## 4.2 Usability of software

- **NFR-2** - The app will support screen readers, offer language choices, and be designed for easy navigation to ensure accessibility for all students. Effectiveness evaluated through usability testing.

## 4.3 Software performance

- **NFR-3** - *e-Menza* aims for meal orders and feedback processing within two seconds and 99.9% uptime during peak dining hours. Assessed through peak load testing and uptime monitoring.

## 4.4 Software execution and environment 

- **NFR-4** - *e-Menza* will be optimized for operation on iOS and Android mobile devices, ensuring functionality across varying light and noise conditions common in dining areas. Compatibility with the latest two versions of each operating system will be maintained.

## 4.5 Security and privacy

- **NFR-5** - The system will enable only SCVZ management to view detailed reports on customer feedback and meal popularity, ensuring sensitive data is accessible exclusively to authorized personnel.
- **NFR-6** - The system will process and store student data in strict compliance with GDPR regulations, guaranteeing privacy and data protection rights.

## 4.6 Additional information
there is no additional information regarding the nonfunctional requirements

# 5. WIREFRAMES

## 5.1 Login page and main menu wireframe
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/LOGIN%20page.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/LOGIN%20page.jpg)
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Main%20menu.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Main%20menu.jpg)

## 5.2 Meal ordering wireframe
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/meal%20ordering%20image.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/meal%20ordering%20image.jpg)

## 5.3 Feedback submission wireframe 
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Feedback%20sumbission.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Feedback%20sumbission.jpg)

## 5.4 Wireframe for getting reward points after submitting meal feedback
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Feedback%20Reward%20Page.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Feedback%20Reward%20Page.jpg)

## 5.5 Wireframe of reward program with points balance and available rewards
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Rewards%20overview.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Rewards%20overview.jpg)

## 5.6 Daily menu wireframe
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Daily%20menu%20display.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Daily%20menu%20display.jpg)

## 5.7 Order and feedback history wireframe
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Order%20history.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Order%20history.jpg)

## 5.8 Payment summary wireframe available after ordering meal through e-Menza
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/payment%20method.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/payment%20method.jpg)

## 5.9 Wireframe of detailed report generator based on customer feedback and meal popularity for SCVZ management
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Detailed%20Report%20View%20for%20SCVZ%20Management.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/Detailed%20Report%20View%20for%20SCVZ%20Management.jpg)

## 5.10 Interactive prototype of e-Menza
[![image](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/interactive%20prototype.jpg)](https://github.com/foivz/pi2024-zadace-dsedlan22/blob/master/Documentation/interactive%20prototype.jpg)