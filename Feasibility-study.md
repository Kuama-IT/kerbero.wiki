# Feasibility study
All the technologies used on this project will be studied and tested and the information will be saved here.
## Plugin interface
The platform must provide an interface for the smart door lock APIs. For each devices or providers (Nuki ecc...) must be implemented a plugin based on the API of the corresponding ones. Finally the interface interacts with the application, providing the information and an indirect channel to communicate with the devices. 
### Nuki API
Nuki is a smart door lock provider
[Nuki APIs](https://developer.nuki.io/c/apis/15)
Nuki provides 4 types of APIs:
* **Web API** control directly the Smart Lock.
* ** Bridge HTTP-API** offers simple endpoints to list all available Nuki Smart Locks, retrieve their current lock state and perform lock operations. When using the Nuki Software Bridge, all configuration is done inside the Nuki Bridge App instead of the Nuki App.
* **Bluetooth API** contains the documentation for the protocols used to interact with the lock, can be useful to find encryption examples.
* **Apps URL Scheme** offers simple methods to interact with the Nuki App on an iOS or Android smartphone in order to perform tasks like deeplinking to a specific Smart Lock or passing over invite codes.
