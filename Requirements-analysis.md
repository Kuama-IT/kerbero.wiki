# Requirements analysis
## Overview
The application provides a one-point access for multiple smart lock device APIs. It is strongly oriented on check-in/check-out of guests for short rent houses and apartments. The system will be integrated with AirBnB and Booking in order to provide to the host the possibility to give a temporary key, which expires at the end of the booking. Moreover, the application should be compliant with the most number of open APIs for smart locks. In order to do that, must be implemented an interface for developing plugins for each of the devices or providers.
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
* AirBnB/Booking integration
  * profile connection
  * booking management
  * send temporary keys(based on reservation)
* Android/iOS integration
  * widget
  * notification toggle...

## Use cases
### General
![basic excalidraw](https://user-images.githubusercontent.com/34419844/185957974-c928f664-b614-4558-9f7e-ac90eadda071.png)

The host must authenticate in the platform. Then he can manage his devices(/houses) and create a key for the host manually or he can link the AirBnB/Booking account. In the last case the system detects an upcoming reservation and send the key to the guests. In both of the cases, the host must select a device for which create the key. In order to add and manage supported devices the host can use the dedicated section.
A guest must be able to receive the key and use it, without authentication. He must have the possibility to save the key and to use it to open and close the door.

### Authentication
![Untitled-2022-08-22-1725 excalidraw](https://user-images.githubusercontent.com/34419844/185960373-81614db8-cd89-445e-ab7c-878174ed3094.png)

The application should be able to create a new administrator account through a sign up process, to login in with an existing account and to link an AirBnB/Booking account.

### Devices management
![devices excalidraw](https://user-images.githubusercontent.com/34419844/185964084-bc852b1e-bd82-48d6-a104-b427379080f1.png)

The application should be able to:
* show the list of all the available devices
* add a new device, with the related flow
* remove a device
* edit or update the information about a device
* show statistics and information as:
  * status
  * active keys
  * access history