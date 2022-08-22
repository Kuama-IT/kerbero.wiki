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

