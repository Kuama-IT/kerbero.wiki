All the technologies used on this project will be studied and tested and the information will be saved here.
# Plugins interface
The platform must provide an interface for the smart door lock APIs. For each devices or providers (Nuki ecc...) must be implemented a plugin based on the API of the corresponding ones. Finally the interface interacts with the application, providing the information and an indirect channel to communicate with the devices. 

The following vendors propose an API only to access basic functions, like sending invitation ecc... . Advanced features can be used after a partnership with the vendor itself.
The functions (discover until now) which are not available are:
* device pairing;
* bluetooth opening with invitation. 

For those below you must used the vendor application.
A list of vendors: 

|                                  | Nuki | Kisi | Salto | Latch | Operto | Yale/August |  Brivo |
|----------------------------------|:----:|:----:|:-----:|:-----:|:------:|:-----------:|:------:|
| Host device pairing without app  |   x  |   x  |   x   |   ?   |    ?   |    x\**     |    x   |
| Invitation acceptance without app|   x  |v\*** |   v   |   ?   |    ?   |     v       |    v   |
| Smartlock API not required       |   v  |   x  |   v   |   ?   |    ?   |     v       |    x   |
| Lock/Unlock without app          |   x  |   v  |   v   |   ?   |    ?   |     v       |    v   |
| Ask for more integration         |   v  |   v  |   ?   |  v\*  |   v\*  |     ?       |    ?   |
| Already offers a STRT service    |   v  |   v  |   x   |   x   |    v   |     x       |    x   |

\*(no access without) \
\**(wi-fi only - need a code) \
\***(white labelling)

## Nuki
Nuki is a smart door lock provider with open APIs. HW and SW are proprietary, but they offer to the community a way to interact with their products. The Nuki framework is divided in different module. The device is attached to the door lock and it manages the opening and the closing of the key. It communicate with the phone via Bluetooth with a mobile application as client. With a Bluetooth connection you can basically manage everything of the application. The application does not require an account login, if you are a guest. The authentication is application based with an "invitation system". The invited guest receives a 6-PIN from the administrator, then the application is enable to open and close the lock. 
The remote communication is possible thanks to the bridge. Is a different module, which must be bought in addiction. The bridge connects the device to the WLAN and made him available from the internet. 

<img src="https://user-images.githubusercontent.com/34419844/185937485-7d5934da-c4e7-4fe5-a1b5-b590c0cc1762.png" alt="drawing" width="500"/>

The last module available is the Nuki Web, is a web client to manage the multiple devices remotely. This interface requires authentication (easily with Google or Apple). From there is available all the options of the APIs.

### Nuki APIs
[Nuki APIs](https://developer.nuki.io/c/apis/15)
Nuki provides 4 types of APIs:
* **Web API** control directly the Smart Lock.
* **Bridge HTTP-API** offers simple endpoints to list all available Nuki Smart Locks, retrieve their current lock state and perform lock operations. When using the Nuki Software Bridge, all configuration is done inside the Nuki Bridge App instead of the Nuki App.
* **Bluetooth API** contains the documentation for the protocols used to interact with the lock, can be useful to find encryption examples.
* **Apps URL Scheme** offers simple methods to interact with the Nuki App on an iOS or Android smartphone in order to perform tasks like deeplinking to a specific Smart Lock or passing over invite codes.

#### Web API
The Web API is organized by a swagger. The commands follows this call syntax:
`curl -X GET --header 'Accept: application/json' --header 'Authorization: Bearer API_token' 'https://api.nuki.io/ACTION'`
ACTION describes the command to be sent (ex. smartlock/...), the API_token is coming from the authentication process.
The web API authentication follows the OAuth2 philosophy. The user will be asked to insert his Nuki credential and the API returns the the token to use during the calls. \
There are two ways to authenticate with OAuth2:
* **Implicit** the token last for an hour
* **Code Flow** the token last until the client will not change the password of the Nuki account.

The host can access with the OAuth2 and then send invitation through the API.

##### Pair a device
In order to pair a device through the Web APIs, the user must use the Nuki Apps. 
The mandatory steps are:
* Setup device with Nuki App
* Connect to a Nuki Web Account through the Nuki App
* Activate API either through
  * OAuth2 Flow (Log in with Nuki Web credentials and grant scope to the integrator) OR
  * Manually activate at [https://web.nuki.io/#/pages/web-api 10](https://web.nuki.io/#/pages/web-api) and create an API token for the account

[Discussion on pairing](https://developer.nuki.io/t/put-smartlock/8650/5)
They're open to discuss to extend their APIs.


## Kisi API
BAD: Must be activated the API token for each smartlock.

# STHRS APIs
## Booking APIs
The APIs are accessible only with a Partner account (except for the demand API)

## AirBnB APIs
The APIs are accessible only with a Partner account (except for the demand API)