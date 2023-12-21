# Admin-User

For security reasons you can change the Admin-User and password here. The Admin-User has no other rights on the device (is not a regular user). If you want a Admin available as user, you need to register "admin" as user.

![Administration_Admin](https://github.com/trlink/LoRaLink/assets/57213091/7a569796-1f88-4727-97dc-9949280af18c)



# Access Point

You can configure the access point on this tab. If you leave the password empty, the AP is open:

![Administration_AP](https://github.com/trlink/LoRaLink/assets/57213091/18862744-b779-44f0-afbf-99e551394d64)

You can disable SSID broadcasting by checking the "Hide network?" checkbox.


# WiFi Access

On this tab you can configure the WiFi-Network to use for NTP, DDNS and Client / Server connections. If you have a DDNS subscription, you can also set the DDNS update on this tab.

# LoRa-Link

On this tab you can configure the internal LoRa-Link server or client.

# Settings

## Device Type

The following types are supported:

| Device Type | Description |
| --- | --- |
| Personal | This device is a personal device, it has no fixed location and it does not accept new user registrations, or stores messages for other users...Before switching to personal, you should choose "Rersonal - Repater" and create your account on this device.| 
| Personal - Repeater | This device is a personal device, it has no fixed location but it accept user registrations and stores messages for other users... You can use this device in the family, where you share it among all users... |
| Repeater - Public Access | This device is a public device, it has a fixed location and it accept user registrations and stores messages for users... |
| Repeater - No Public Access | This device is only a repeater, it has a fixed location and only forwards the Network data...WLan Access will be turned off after 5 minutes after start.|

You should choose the correct type, because this has influence on the routing mechanism: Repeaters are preferred when routing messages...

## Device Node ID

This is the unique node ID. 

## Device Name

Name of the device (should be unique!). The name shouldn't contain special chars.


## Device Position

The position of the device, which will be send if no GPS-Receiver is connected.



# User Management

On this tab, you can manage existing users (delete, block, reset password).


# Files

You can browse the file system, download the configuration, update or delete files on this tab.

# Device

On this tab, you can reset the device (if you want to apply new firmware, after you have uploaded a binary, or after config changes).
