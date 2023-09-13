# **First deliverable**

## **1. Introduction**

### **1.1. Purpose**
The number of pictures, we take nowadays is quite usual for the apps we use to run out of
storage, this is also a problem because at the time we decide to organic our galleries it takes
way too much time, time that we desire to reduce with our app.
### **1.2. Scope**
Describe the scope of the software under consideration by:
1. it’s a picture administrator with storage capabilities
This document specifies the requirements for an online picture administration application.
The app will allow users to:
* Picture storage
* Picture filtering
* Search based on the natural language.
* Browse pictures within the app.
* Import pictures from the device.
* Export pictures to the device.
* Delete images from the app.
The product will be capable of analyzing natural language, allowing the user to easily
communicate
## 1.3. Product Overview
### 1.3.1. Product Perspective
Our system integrates a user system that allows only the user to access their information. The
system will be capable of facial recognition, which allows it to sort the images based on the
user's input, which is given by a form within the page.
The system will contain a form-based user sign-in/register to secure the user data and make it
only accessible to them. The user will also be capable of uploading, downloading, accessing, and
administrating their images. At last, the user can use a form to search or sort images based on
natural language.
We will implement APIs and SDKs for the image sorting system, improving the performance,
usability, and scalability of the product. Furthermore, we'll use a Django connection from the
storage, Python, C++, and other languages to construct the product and a DRIVE account for the
storage of images. This last limitation of the actual project is something to change if it were to go
to a professional space.
Effective communication interfaces play a pivotal and indispensable role in orchestrating
seamless and harmonious interactions within the intricate framework of our platform. At the very
heart of our robust communication infrastructure is the prominent utilization of HTTPS, a
sophisticated and robust protocol meticulously designed to guarantee the impervious and
encrypted transmission of crucial data across the vast expanse of the digital realm.
This paramount layer of security serves as the bedrock upon which the entire spectrum of
interactions within our platform is meticulously woven. By harnessing the power of HTTPS, we
not only safeguard the integrity of the data flowing through our network but also provide an
unwavering assurance to our users that their sensitive information remains shielded from the
prying eyes of unauthorized entities.
In the dynamic landscape of modern technology, where privacy and data security have become
non-negotiable imperatives, our resolute commitment to HTTPS underscores our dedication to
establishing a secure and trustworthy environment for every user. Each interaction, whether it
involves uploading cherished memories, accessing vital resources, or forging meaningful
connections, is underpinned by the steadfast protection afforded by this formidable security
framework. 
HTTPS thus serves as the sentinel safeguarding the sanctity of our digital ecosystem, instilling
confidence, and peace of mind in our users as they navigate our platform's myriad avenues.
Through this fortified communication conduit, we empower users to seamlessly traverse the
virtual landscape, secure in the knowledge that their data remains cocooned within an
impenetrable fortress of encryption. Thus, we elevate their overall experience and foster a
profound sense of trust in the integrity of our platform's interactions.
The maximum storage right now is 30GB.
For a nice experience with the system, the advised allocation is 2 to 4 GB of ram consumption,
though 1 GB of RAM is sufficient for usage.
(Based on Django standards)
Accessing our platform should be a breeze for users, regardless of their device or medium. We've
designed our platform to be seamless and immersive, whether you're on a desktop computer or a
mobile device. And we've made sure that our platform is compatible with a wide range of web
browsers, so you can use the browser that works best for you.
English is our primary language, as we believe it's a common language that can connect with
users from all backgrounds. Our commitment to accessibility is a critical part of our mission. We
aim to empower our users with an experience that transcends language, location, and
background. Whether you're a seasoned tech expert or a first-time user, we want to make sure
that everyone can participate and feel empowered on our platform - a dynamic intersection of
technology and human connection.
### 1.3.2. Product functions
Our platform offers a valuable feature for storing and filtering images that significantly improve
their management. Nevertheless, due to limited storage capacity, it is necessary to compress the
images to optimize space and ensure that the system operates efficiently. By compressing
images, we can reduce their size without sacrificing their quality, enabling users to store more
images without worrying about storage limitations. This feature enhances the user experience by 
providing a reliable and efficient storage solution for businesses and individuals alike.
### 1.3.3. User characteristics
The demographic we aim to serve are individuals who have a passion for photography and
have amassed a significant collection of photos over time. They face the challenge of finding
adequate storage space to accommodate their growing photo library and struggle with
organizing their images in a way that is efficient and effective.
### 1.3.4. Limitations
The limitations we have with our app are:
* Storage capability
* Online capability
* Clarity on the natural language
* Capacity of scalability with user increase
### 1.4. Definitions
* **API:** Application Programming Interface

* **SDK:** Software development kit

* **SRS:** Software requirements specifications

* **HTTPS:** Hypertext Transfer Protocol Secure

## 2. References
Davis, A. M. (Ed.). (2015). Software Requirements: Objects, Functions, and States (Vol.
1). CRC Press.
• Sommerville, I. (2016). Software Engineering (10th ed.). Pearson.
• ISO/IEC/IEEE. (2019). Systems and software engineering - Requirements
engineering. ISO/IEC/IEEE 29148:2018.
Dillenberger, D., Schumacher, M., & Vierhauser, M. (2019). A survey of
traceability in requirements engineering and model-driven development.
Information and Software Technology, 109, 104-129.
• Bauer, L., & King, M. (2019). Why Use HTTPS? Retrieved from
https://developers.google.com/web/fundamentals/security/encrypt-in-transit/whyhttps
• European Commission. (2016). Regulation (EU) 2016/679 of the European
Parliament and of the Council of 27 April 2016 on the protection of natural persons
with regard to the processing of personal data and on the free movement of such
data, and repealing Directive 95/46/EC (General Data Protection Regulation).
Official Journal of the European Union, L 119/1.
• Information Commissioner's Office. (2021). Guide to the General Data Protection
Regulation (GDPR). Retrieved from https://ico.org.uk/for-organisations/guide-todata-protection/guide-to-the-general-data-protection-regulation-gdpr/
• World Wide Web Consortium (W3C). (2021). Web Content Accessibility
Guidelines (WCAG) Overview. Retrieved from
https://www.w3.org/WAI/standards-guidelines/wcag/
• U.S. National Institute of Standards and Technology (NIST). (2020). Special
Publication 800-53: Security and Privacy Controls for Information Systems and
Organizations. Retrieved from https://csrc.nist.gov/publications/detail/sp/800-
53/rev-5/final
• ISO/IEC/IEEE. (2011). Systems and software engineering - Life cycle processes -
Requirements engineering. ISO/IEC/IEEE 29148:2011.
• International Electrotechnical Commission (IEC). (2021). IEC 61508: Functional
safety of electrical/electronic/programmable electronic safety-related systems.
Retrieved from https://www.iec.ch/standards/iec-61508-ed2-0
• Wohlin, C. (Ed.). (2012). Guidelines for snowballing in systematic literature
studies and a replication in software engineering. In Proceedings of the 18th
International Conference on Evaluation and Assessment in Software Engineering
(pp. 1-10).

## 3. Specific requirements
### 3.1. External interfaces
Does not apply.
### 3.2. Functions
* FR01 - The product must have a form in which the user can upload their photos.
* FR02 - On the main screen, the product should have a form in which the user can log in
* or create an account.
* FR03 - The product must allow the user to view the photos they have uploaded.
* FR04 - The product could allow the joining of several filters.
* FR05 - The product should not have integration with social networks to share directly
* with the application.
* FR06 - The product could integrate a function to compress your photos.
* FR07 - The product could have a function that allows for increasing the quality of a
* photo.
* FR08 - The product should not access or modify local storage.
* FR09 - The product will not share user photos.
* FR10 - The product must allow the user to remove or delete photos from it.
* FR11 - The product will only allow the user to access their photos.
* FR12 - The product should allow the user to upload all data that is allowed.

### 3.3. Usability requirements
* UR01 - The page must be usable for a maximum of 5 minutes after the first interaction.
* UR02 - The user must be able to create an account in a maximum of 10 minutes.
* UR03 - The page must be able to be displayed correctly on multiple devices.
* UR04 - The page must work on different platforms: Google, Safari, and Edge.
* UR05 - The system must allow the user to change the horizontal and vertical views.
### 3.4. Performance requirements
* PR01 - The photos will have a maximum weight of 200 kb.
* PR02 - If the cloud storage is a maximum of 20 Gb, the product must support a maximum
* of 15 users at a time.
* PR03 - The user will only have access to 4,500 photos.
* PR04 - The upload of photos should not take more than 5 minutes after the user indicates
* that they want to see the gallery.
* PR05 - The page must refresh at least 5 minutes after the user uploads their new photos.
**### 3.5. Logical database requirements**
• DR01 - The database should organize users by subfolders.
• DR02 - Photos should be tagged from the start to facilitate AI insight.
• DR03 - The database must have a reserved space to guarantee its correct functioning.
• DR04 - The administrator must be able to manage the database without running the
server.
• DR05 - The database must be running 100% of the time.
**### 3.6. Design constraints**
• The user data shall never be shared with external services.
• The product must pass international information regulations.
• The product must not authorize bots to use the system.
• The system cannot access information outside the authorized by the user.
• The app shall not retain data if the user deletes their account.
• In case of a data breach the system must inform the user.
 
**## 4. Video**
https://youtu.be/JK-fXAUA8yg

**## 5. Project management**
https://github.com/jdmartinev/ProyectoPI_wiki.git

# Second deliverable
## 1. Architecture & Data

### 1.1. Deployment Diagram
[[figs/DiagDeploy.drawio.png]]

### 1.2. Component Diagram

[[figs/componentes.drawio.png]]

### 1.3. Data Model

[[figs/dataModel.drawio.png]]

## 2. Mockups
[[figs/DiagNav.png]]

## 3. Repository
https://github.com/Juanz231/PicStrainer.git
## 4. Video

https://youtu.be/A10kWGkBlDk?si=rD61aRbDY356jkSh

## 5. Project management


