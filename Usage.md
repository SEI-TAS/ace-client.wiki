# Pairing Process
In order to use the AAIoT components, the Client and RS need to be first paired to the AS.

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

# Permission Setup
To allow the client to access specific resources of the RS, permissions for it need to be set up in the AS.

1. With the AS running and the client already paired, go to the "Paired Clients" tab.
1. For the client in the table you want to configure, click on the "Permissions" button.
1. On the Permissions window that shows up, add each permission:
  1. Select the IoT device from the drop-down list that you want to give the Client permissions to.
  1. Select the Scope that you want to allow that client to access.
  1. Click on Add Permission.
  1. Repeat these sub-steps until all scopes that are required have been added for this Client.
1. Close the Permissions window.

