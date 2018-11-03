Welcome to the ESP32-RMT-server wiki!
# Status
The code compiles and runs on an Adafruit ESP32 Feather board.  I have an IR LED and driver circuit implemented and connected to the board.  I have a web page with JavaScript that sends commands to the ESP32.  The visible LED (for debug feedback) on the board blinks like it should after the POST request is decoded.  I have succeeded in muting my Vizio TV.

This application seems to be stable.  It has all of the functionality that I plan to implement.  I am calling it released.

# Example
I tested the following code to successfully mute my Vizio TV.  It is NEC format with device code 0x04 and function code 0x09, when decoded as least-significant-bit transmitted first.

t,8973,-4394,579,-500,579,-500,579,-1605,579,-500,579,-500,579,-500,579,-500,579,-500,579,-1605,579,-1605,579,-500,579,-1605,579,-1605,579,-1605,579,-1605,579,-1605,579,-1605,579,-500,579,-500,579,-1605,579,-500,579,-500,579,-500,579,-500,579,-500,579,-1605,579,-1605,579,-500,579,-1605,579,-1605,579,-1605,579,-1605,579,0

The durations shown in channel clock periods are equal to the duration in microseconds because I chose a channel clock of 1MHz.  If you choose a different channel clock frequency, you will need to scale your durations accordingly.

## For example:
* You choose a RMT_CLK_DIV value of 100. Your resulting channel clock will be:
  * Frequency = 80MHz / 100 = 800KHz
  * Period = 1.25 microseconds
* Multiply your desired durations in microseconds by 0.8 to get the duration in channel clock cycles.  Round to the nearest integer, because the RMT accepts only integer values.

# About CORS
A full description of CORS is beyond the scope of this WIKI.  This short description explains the CORS implementation in this application.  See online resources for more information.

The Same-Origin-Policy is an industry-standard browser function that protects information from one web site from being accessed by software from a different web site.  The restrictions are fairly stringent.  Exceptions to this policy are allowed using Cross-Origin-Resource-Sharing (CORS).

The software in this application was designed to be delivered from a traditional web server, such as a Raspberry Pi to a client browser. The client browser then transmits POST requests directly to an ESP32 board. Because this ESP32 board is not the same web device as the web server, same-origin-policy restricts what the software delivered (and owned) by the Raspberry Pi can communicate to the ESP32 board.

There are complex protocols to enable this CORS communication, but this application uses the simple method.  It sends a **POST** request with Content-Type **text/plain**.  This simple request does not require CORS authorization.  It does restrict **ANY** response from the ESP32, including the simple HTTP response, such as **OK** from being received by the client browser software.  As a result, the browser sending the POST request to the ESP32 cannot know whether the ESP32 correctly decoded the POST data.  This application sends a response, and the response can be received by the browser, but the browser does not deliver that response to the JavaScript that sent the POST request.


|  | Raspberry Pi Web Server | Web browser on computer or phone | ESP32 Feather |
|  | --- | --- | --- |
| 1 |  | The browser requests a web page from the web server. |  |
| 2 | The server delivers HTML and JavaScript to the browser. |  |  |
| 3 |  | The user selects a command from the web page to send to the ESP32. |  |
| 4 |  | The browser sends the POST command to the ESP32 |  |
| 5 |  |  | The ESP32 receives the POST command, decodes it and sends the information to the RMT peripheral. |
| 6 |  |  | The ESP32 RMT peripheral transmits the coded information from the output pin to the IR LED. |