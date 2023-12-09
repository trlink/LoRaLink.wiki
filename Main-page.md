Welcome to the LoRaLink wiki!

I will add more stuff from time to time...

# Build Environment

Please check the build.html file what things to use, to get the code on your ESP.


# Application Description 

This project uses Tasks, persistant tasks which are stored in a file based database and threads... It stores the data on a SD-Card. 

Even if supported in the Code, SPIFFS or LittleFS are a good choice. Initially I started with SPIFFS but ran into the problem, that files get corrupted when using fseek() and read and write in a file at a regular base. This always resulted in a damaged file. LittleFS caused more trouble than SPIFFS, so I stopped that experiment and switched directly to SD-Card, which worked out of the box and was faster then SPIFFS. SD-Cards are quite cheap and the micro SD adapter can be used as a shield...

Later on, after you have a running node, the administration interface has a file uploader, so you don't need to have the SD-card accessible... 

Please also check the comments in the code, this should help a lot...

 

