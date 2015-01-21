# What is Wizzpa?

Wizzpa is a communications architecture to bridge mobile devices and other services through the use of a socket communication layer.

# Wizzpa Availabilty

- Wizzpa is available at this moment for iOS and MacOSX.
- We are looking for people to help port the service to Android and Windows Phone - If you are interested, please get in touch.

# Usage

Wizzpa can be used with any application to enable cross-application communications. It does this through the creation of a secure transit pipe to a well-defined endpoint. These endpoints (defined in the wizzpaservers.plist file) are geo-dns located services that connect to a larger infrastructure.

Wizzpa communicates over port 9327 (tcp) to the endpoints. This socket may change at a later date.

# Backend

The server side socket layer is based upon Python. Utilizing polling (server side), the API enables clients to connect to the service and receive realtime notifications when messages are available. The socket polling interval is 15 seconds although this may be enhanced at a later date.

If the alias is located on the same endpoint to the alias to which the message is intended, the service relays the message immediately without delay.

# Extras

In the build of Wizzpa is the capability to trigger notifications (remote notifications) to the device of the alias registration if offline with a custom package / message etc. No advertising or such is used in this process what-so-ever.
