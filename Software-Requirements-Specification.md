[SRS Document PDF](https://github.com/Loudrock-510/CS_401_Communication_Project/blob/main/Files/SRS_Document.docx.pdf)

# 1. PURPOSE

# 1.1. SCOPE
This document will catalog the user, system, and hardware requirements for the communication application. It will not, however, document how these requirements will be implemented.

# 1.2. DEFINITIONS, ACRONYMS, ABBREVIATIONS


# 1.3. REFERENCES
- [Use Case Specification Document](https://github.com/Loudrock-510/CS_401_Communication_Project/blob/main/Files/Comms_Project_CS401_Group_7_UML_Use_Case_Diagram_2.png)
- [UML Use Case Diagram Document](https://github.com/Loudrock-510/CS_401_Communication_Project/blob/main/Files/UseCaseDiagramVersion2_Oct_30_2025.PNG)
- [Class Diagrams](https://github.com/Loudrock-510/CS_401_Communication_Project/blob/main/Files/User.png)
- [Sequence Diagrams](https://github.com/Loudrock-510/CS_401_Communication_Project/blob/main/Files/CamScanner_10-01-2025_19.49_1.jpg)

# 1.4. OVERVIEW
The application is a client-server messaging system designed to be scalable to a large number of users. The system supports both direct messaging between two users and group messaging with three or more participants. To ensure accountability and security, the application maintains immutable chat logs that record message content, sender and recipient IDs, and timestamps.

# 2. OVERALL DESCRIPTION

## 2.1. PRODUCT PERSPECTIVE

## 2.2. PRODUCT ARCHITECTURE
The system will be organized into 3 major modules: the User module, the Server module, and the Messaging module.  

## 2.3. PRODUCT FUNCTIONALITY/FEATURES
The high-level features of the system are as follows (see section 3 of this document for more detailed requirements that address these features):

## 2.4. CONSTRAINTS
- The program should not include any databases, libraries, frameworks, or other
technologies.  

## 2.5. ASSUMPTIONS AND DEPENDENCIES
- It is assumed that the server is running when a user wants to connect.  
- The Users device is dependent on have a Java Runtime Environment to run the Program.  
- It is assumed that the User device has a network interface card to connect to the server.  
**Assumption Example:** It is assumed that the maximum number of users at a given time is 15,000.  

# 3. SPECIFIC REQUIREMENTS

## 3.1. FUNCTIONAL REQUIREMENTS

### 3.1.1. Common Requirements
- 3.1.1.1 Privacy will be minimized in the system design where all administrators will have read access to all chat logs but must not be able to modify the logs.  
- 3.1.1.2 The system should support both synchronous communication (real-time message delivery and display when both users are online) and asynchronous communication(in a situation where the other user is offline).  
- 3.1.1.3 The application should be scalable to a large number of users with little or no difference in runtime.  
- 3.1.1.4 All users should be able to interact with the application through a GUI implementation.  
### 3.1.2. User Module Requirements
- 3.1.2.1 Users should be allowed to log in using their issued ID and PIN, both of which are alphanumeric strings between 6 and 20 characters in length.  
- 3.1.2.2 IT/Admins should be able to log in through the same system.  
- 3.1.2.3 IT users should be able to create new users, picking a unique username, password, and ID.  
- 3.1.2.4 Users should be notified of new messages. 
- 3.1.2.5 Users will be assigned roles (IT or non-IT) upon successful login using credentials provided by IT.
### 3.1.3. Server Module Requirements
- 3.1.3.1 Chat logs should be immutable and cannot be deleted.  
- 3.1.3.2 Chat logs should be accessible asynchronously.  
- 3.1.3.3 Chat logs should only be accessible by users with IT/Admin privileges.  

### 3.1.4. Messaging Module Requirements
- 3.1.4.1 Messages should only contain text supported by the UTF-8 standard.  
- 3.1.4.2 Once added to a chat, users should not be able to leave the conversation.  
- 3.1.4.3 Users should be able to exchange direct messages between two users or participate in group chats with three or more users.  
- 3.1.4.4 Each message should be logged with a timestamp, sender ID, recipient ID(s), and message content.  
- 3.1.4.5 Messages should be limited to a maximum of 1000 characters.  
## 3.2. EXTERNAL INTERFACE REQUIREMENTS
- 3.2.1 The communication should happen over TCP/IP.  

## 3.3. INTERNAL INTERFACE REQUIREMENTS
- 3.3.1 Error handling and retry mechanisms should be defined to prevent message loss or corruption.  

