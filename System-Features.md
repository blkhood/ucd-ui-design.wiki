| 4.1 System Feature |
|-------------|
| 4.2 System Feature 2 (and so on) |
| 4.3 Other Nonfunctional Requirements	 |
| 4.4 Communications Interfaces |
| 4.5 Safety Requirements |
| 4.6 Security Requirements |
| 4.7 Software Quality Attributes |
| 4.8 Business Rules |

# 4.	System Features
This section is dedicated to the features of the Dementia-app, their explanation and how they are being used to achieve the target user requirement.

## **4.1	Remote location monitoring**
* #### REQ-1: remote server connection
### 4.1.1	Description and Priority	
Users can directly monitor and report on the location of the patient over an internet connection. Since this is the ultimate point of the product it of HIGH priority, cost associated with hosting a p2p (peer to peer) connection server is marginal as well as the cost of GPS tracker and or a mobile application for a smartphone.
This feature is also the more challenging feature to implement and carries a medium to high risk ; 6-7
### 4.1.2	Functional Requirements
Software needs a connection to the remote device via a WIFI connection, this connection, is established via a p2p server. The server is being sent a feed from the GPS sensor that declared the location (coordinates) of the PwD and this information is relayed to the caregiver. [Primary] anticipated errors/breaking points are the points at which the PwD cannot connect to the remote server, this is due to either a roaming/WIFI connection issue or to an issue with the server itself – the client side connection dropping out due to 3G connection shouldn’t be an issue since any action that resembles the PwD being lost or in danger (i.e. the device losing battery or connection) then the medical services will be contacted and their last known location used as a point of reference when finding said patient.
	
Appendix
For further testing we must evaluate the response time including the time needed for said signal to be sent (and received) via the server.

## **4.2 Remote activity monitoring**
* #### REQ-1: remote activity monitoring
### 4.2.1 Description and Priority
Remote activity is a function that will allow the user to view and record the PwD’s activities, these activities will be recorded via server connection (view 4.1 – remote server connection) which receives sensor data in updates from the sensors attached to the PwD’s self, all the while they are in a remote location (in relation to the primary user). 
Cost is marginal since the implementation of a remote monitoring server already entails the capability to record and store data on it, meaning the server could be used for multiple things while the only significant investment being the initial server/server side solution purchase. Risk of establishing a server and device software that records and stores distinctively different types of data is high, since this is very error prone and could require several iterations before the data recording is accurate, rate the risk at 8.
### 4.2.2 Functional Requirements
Activity is the instance of a sensor recording –
	
## **4.3 Task management**
* #### REQ-1: creation and management of ‘remote-user’ tasks	
### 4.3.1	Description and Priority
<Provide a short description of the feature and indicate whether it is of High, Medium, or Low priority. You could also include specific priority component ratings, such as benefit, penalty, cost, and risk (each rated on a relative scale from a low of 1 to a high of 9).>
### 4.3.2	Functional Requirements

## **4.4 User-authentication**
* #### REQ-1: primary-user-side server connection and authentication
### 4.4.1 Description and Priority
High priority feature
	sensitive data being transferred and the remote-access within the application the solution must provide a secure solution to authenticate users and prevent any unauthorized 3rd party to access data meant for the caregiver. Logical restriction to help secure the access to the server could be the tracking of IPs and allowing users to block any connections to the server made outside the IP (since the location of client’s device is static)
### 4.4.2 Functional Requirements
The software must connect via internet to the server but not before authenticating the client side user as being the caregiver - this is established with two factor authentication (2FA) which holds a private and public key (former being known to the user only) to establish a connection between the server and client side application.