# Asynchronous.py

## Variables

+ **PORT '/dev/ttyAMA0'** - UART port location.
+ **BAUD_RATE = 9600** - UART baud rate.
+ **packetQueue = Queue.Queue()** - Queue used to store incoming data packets prior to processing.
+ **user_ID** - e.g. 'cundall'. User ID used to create target Thingspeak account.
+ **user_key** - write API key found at https://thingspeak.com/account, allows read & write operation
+ **field1name** e.g. 'Dry Bulb Temperature - *C' - Multiple field names, used to name field in Thingspeak prior to upload
+ **headers = {"Content-type": "application/x-www-form-urlencoded","Accept": "text/plain"}** - required HTTP headers 
+ **conn = httplib.HTTPConnection("api.thingspeak.com:80")** - Thingspeak http connection address

