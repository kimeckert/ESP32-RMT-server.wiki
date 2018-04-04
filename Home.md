Welcome to the ESP32-RMT-server wiki!
# Status
The code compiles and seems to execute on an Adafruit ESP32 Feather board.  I have an IR LED and driver circuit implemented and connected to the Huzzah32.  I have a web page with JavaScript that sends commands to the ESP32.  The visible LED (for debug feedback) on the Huzzah32 board blinks like it should after the POST message is decoded.  I have succeeded in muting my Vizio TV.

I have lots of testing to do on other IR-controlled units in my house.  The demo HTML file is uploaded to the GitHub site and was used for my testing.

The code is effectively beta.  Have fun with it.  I will update both the application and the web page as I find issues and enhancements.

I will eventually integrate this ESP32 in my home control application.  That will be a different repository.

# Example
I tested the following code to successfully mute my Vizio TV.  It is NEC format with device code 0x20DF and function code 0x906F.  Your decode of the transmitted bits may vary, depending on whether you use least-significant or most-significant bits transmitted first.

t,9006,-4471,566,-566,551,-574,554,-1693,528,-601,553,-574,526,-600,554,-574,553,-574,526,-1720,556,-1691,530,-01,554,-1690,561,-1690,555,-1691,590,-1659,564,-1688,555,-1693,556,-574,525,-601,526,-1720,529,-600,526,-600,554,-574,553,-574,553,-574,554,-1693,529,-1719,529,-601,553,-1694,555,-1693,556,-1694,554,-1693,560,0

The durations shown in channel clock periods are equal to the duration in microseconds because I chose a channel clock of 1MHz.
