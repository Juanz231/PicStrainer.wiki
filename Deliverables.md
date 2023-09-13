## **1. Introduction**
# **1.1. Purpose**
The number of pictures, we take nowadays is quite usual for the apps we use to run out of
storage, this is also a problem because at the time we decide to organic our galleries it takes
way too much time, time that we desire to reduce with our app.
# **1.2. Scope**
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
# 1.3.1. Product Perspective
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
# 1.3.2. Product functions
Our platform offers a valuable feature for storing and filtering images that significantly improve
their management. Nevertheless, due to limited storage capacity, it is necessary to compress the
images to optimize space and ensure that the system operates efficiently. By compressing
images, we can reduce their size without sacrificing their quality, enabling users to store more
images without worrying about storage limitations. This feature enhances the user experience by 
providing a reliable and efficient storage solution for businesses and individuals alike.
# 1.3.3. User characteristics
The demographic we aim to serve are individuals who have a passion for photography and
have amassed a significant collection of photos over time. They face the challenge of finding
adequate storage space to accommodate their growing photo library and struggle with
organizing their images in a way that is efficient and effective.
# 1.3.4. Limitations
The limitations we have with our app are:
* Storage capability
* Online capability
* Clarity on the natural language
* Capacity of scalability with user increase
## 1.4. Definitions
**API:** Application Programming Interface
**SDK:** Software development kit
**SRS:** Software requirements specifications
**HTTPS:** Hypertext Transfer Protocol Secure