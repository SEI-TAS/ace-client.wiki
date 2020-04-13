# Pairing Process
In order to use the AAIOT components, the Client and RS need to be first paired to the AS.

1. Start up the Client as explained on https://github.com/SEI-TAS/ace-client

## Pairing AS and RS
1. Start up the AS server as explained on https://github.com/SEI-TAS/ace-as
1. Start up the RS server as explained on https://github.com/SEI-TAS/ace-rs
1. On the RS command line input, choose "p" to start up the pairing server
1. On the AS GUI, "Paired IoT Devices" tab, choose either of the pairing buttons to pair the RS.
   * If the RS is in another computer, input its IP address.
   * If the RS is running on the same computer, it is easier to click on Pair W/O Camera. This is less secure but will use some default values to encrypt the pairing channel.
   * The "Pair New IoT Device" button assumes you have a webcam set up in the computer running AS, and a QR code with the key to be used to secure the pairing channel. Details on this: (TODO)
1. A message indicating "Paired completed succesfully" should show up in the AS.

## Pairing AS and Client
1. Start up the AS server as explained on https://github.com/SEI-TAS/ace-as
1. Start up the Client as explained on https://github.com/SEI-TAS/ace-client
1. On the Client, "Paired ASs" tab, click on "Enable Pairing"
1. On the AS GUI, "Paired Clients" tab, click on "Pair New Client".
   * If the Client is in another computer, input its IP address.
1. A message indicating "Paired completed succesfully" should show up in the AS.

