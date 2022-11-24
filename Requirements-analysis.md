## Overview
The application provides a one-point access for multiple smart lock device APIs. It is strongly oriented on check-in/check-out of guests for short rent houses and apartments. The system will be integrated with AirBnB, Booking... in order to provide to the host the possibility to give a temporary key, which expires at the end of the booking. Moreover, the application should be compliant with the most number of open APIs for smart locks. In order to do that, must be implemented an interface for developing plugins for each of the devices or providers.

## Wording
* Short Term House Rent Service (STHRS): a service like Airbnb or Booking.
* Device: physical or logical element.
* Key: authorization to a specific user (or white label user) to access the door.
* House: logic entity coming from a STHRS.

## Functionalities specification
* Users management. (admin-user)
* Devices management. It must be possible to add, remove and edit different devices.
* Keys creation and management. It must be possible to add, remove and edit different keys and see the linked users.
* Key-user temporary binding.
* Access history (with statistics).
* Remote opening and close of the device.
* Notification system
  * new key generated
  * key expiring
  * device status
  * access request
* Nuki APIs integration
  * Nuki profile management ?
  * Nuki key retrieving
  * Nuki key management
* STHRS integration
  * profile connection
  * booking management
  * send temporary keys(based on reservation)
* Android/iOS integration
  * widget
  * notification toggle...

## Use cases
### General
![general excalidraw](https://user-images.githubusercontent.com/34419844/186450996-e8b44ce8-9070-45a2-9eb1-19e75b9756f1.png)

The host must authenticate in the platform. Then he can manage his devices(/houses) and create a key for the host manually or he can link the STHRS account. In the last case the system detects an upcoming reservation and send the key to the guests. In both of the cases, the host must select a device for which create the key. In order to add and manage supported devices the host can use the dedicated section.
A guest must be able to receive the key and use it, without authentication. He must have the possibility to save the key and to use it to open and close the door.

### Authentication
![auth excalidraw-2](https://user-images.githubusercontent.com/34419844/186131557-be0a8f61-0a92-434e-9d0f-6d15d15a0471.png)

The host must authenticate into the application. He can log in/sign up with classic flows. Moreover, the host can have the possibility to recover the password if forgotten. Once he is authenticated, he can access to all the application functionalities. \
Another authentication flow available for the host is the STHRS account link. \
Finally the host can logout, but he will not be able to access the main page (he must log in again).

### Devices management
![devices excalidraw](https://user-images.githubusercontent.com/34419844/186596839-ee8aa429-bd9a-4ac6-adfa-48f13ba0b118.png)

The host can access to a list of devices(/houses) linked with his account. From there, he can:
* add a new device, with the related flow;
* remove a device;
* edit/update the information about a device;
* show statistics and information as:
  * status,
  * active keys,
  * access history.

### Keys management
![devices excalidraw-2](https://user-images.githubusercontent.com/34419844/186186916-08b23a90-1dd0-41e9-84e6-688839493f18.png)
![keydetected excalidraw](https://user-images.githubusercontent.com/34419844/186186952-c1c3c547-2ffa-44e8-bc81-0ef10e96cf83.png)
![archivedkey excalidraw](https://user-images.githubusercontent.com/34419844/186187014-2e9d0154-3a62-4456-b952-804aa4d66301.png)

The host can manage the keys or create a new one. Once he entered in the application, he can see a list of keys. He can also create a new key and start a "creation flow", which consists in: first of all he must select a device, if it is not available or the connection can not be established, the host can open the device status or retry; else the device is reachable and the key can be finally created. Then the host can set the duration, enter the email of the guests and finally he can share the key to the guests.
In the list the host can select a key and perform actions. He can remove the key (revoke the permission to the guests); he can edit the key (modifying initial and expiring date); and finally he can open the details of the key.
When a key expires, the host get notified and the key removed (not from the list, but the guests permissions will be revoked).
If the host has linked the STHRS account, he will be notified if there is an upcoming reservation. From the notification, or in the key list he can start the create key flow, but the validity and expiring date will be already selected based on the STHRS reservation.
### Settings
![settings excalidraw](https://user-images.githubusercontent.com/34419844/186109057-c5114cf1-ed47-480d-808a-b872b4bc9990.png)

From the settings the host has the possibility to: 
* logout;
* link a STHRS account;
* manage general application settings.

### House rental service management
![rental excalidraw](https://user-images.githubusercontent.com/34419844/186177197-59afc1bf-c3c5-4b3f-bf65-fc01156cb60b.png)

The host can link his Kerbero account with a Short house rental service - STHRS (ex. AirBnB, Booking...) -. The host selects a service from the list and can choose to link or unlink the account. In case of linking it starts the login procedure, specific for each of the services. \
Once the host select a service he can also see the house list and select, for each of them, a device to link with. 

## Flow diagrams
### Create key/guest usage
![createflow excalidraw](https://user-images.githubusercontent.com/34419844/186599221-d5f85baf-722d-4d8b-8986-2a137e589e9b.png)

### Add device
![deviceflow excalidraw](https://user-images.githubusercontent.com/34419844/186599051-6077c0e5-8e90-460e-b0a9-b0c5c908fd95.png)

## Entities diagram
![entities excalidraw](https://user-images.githubusercontent.com/34419844/203728416-8630df99-5fcd-4750-b208-521df8308d44.png)

## Sequence diagram
![nukiauthenticationsequence](https://user-images.githubusercontent.com/34419844/189855632-32c58808-4ac5-4c1e-be9a-5573171bddb0.png)

![opensmartlock excalidraw](https://user-images.githubusercontent.com/34419844/203735944-59407c74-49da-4f35-a00c-d8532c6b9f93.png)
