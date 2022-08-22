# Feasibility study
All the technologies used on this project will be studied and tested and the information will be saved here.
## Plugins interface
The platform must provide an interface for the smart door lock APIs. For each devices or providers (Nuki ecc...) must be implemented a plugin based on the API of the corresponding ones. Finally the interface interacts with the application, providing the information and an indirect channel to communicate with the devices. 
### Nuki
Nuki is a smart door lock provider with open APIs. HW and SW are proprietary, but they offer to the community a way to interact with their products. The Nuki framework is divided in different module. The device is attached to the door lock and it manages the opening and the closing of the key. It communicate with the phone via Bluetooth with a mobile application as client. With a Bluetooth connection you can basically manage everything of the application. The application does not require an account login, if you are a guest. The authentication is application based with an "invitation system". The invited guest receives a 6-PIN from the administrator, then the application is enable to open and close the lock. 
The remote communication is possible thanks to the bridge. Is a different module, which must be bought in addiction. The bridge connects the device to the WLAN and made him available from the internet. 

<img src="https://user-images.githubusercontent.com/34419844/185937485-7d5934da-c4e7-4fe5-a1b5-b590c0cc1762.png" alt="drawing" width="250"/>

The last module available is the Nuki Web, is a web client to manage the multiple devices remotely. This interface requires authentication (easily with Google or Apple). From there is available all the options of the APIs.

#### Nuki APIs
[Nuki APIs](https://developer.nuki.io/c/apis/15)
Nuki provides 4 types of APIs:
* **Web API** control directly the Smart Lock.
* **Bridge HTTP-API** offers simple endpoints to list all available Nuki Smart Locks, retrieve their current lock state and perform lock operations. When using the Nuki Software Bridge, all configuration is done inside the Nuki Bridge App instead of the Nuki App.
* **Bluetooth API** contains the documentation for the protocols used to interact with the lock, can be useful to find encryption examples.
* **Apps URL Scheme** offers simple methods to interact with the Nuki App on an iOS or Android smartphone in order to perform tasks like deeplinking to a specific Smart Lock or passing over invite codes.
