Before even get to the code, we must define a messaging protocol between two hosts (in our case, an Arduino and a computer).

Our message packet must have two field: [message length, message bytes]. Message length is the number of bytes (not including the message length itself) in a message. Message length should be represent in byte(s) and the number of byte **represent message length** should be well known between two host. Message bytes are the bytes to be sent. Remember, all message (number and ASCII character) can all be broken down into bytes.

In Python, the most common way to establish a serial port is through using a package called pyserial. You can install it through pip using the following command:

Windows: `pip install pyserial`

Linux: `pip3 install pyserial`

I hide no secret, here's the code for Python side:

``` python
import serial

port_name = "/dev/ttyACM0"
ser = serial.Serial(port=port_name, baudrate=115200, timeout=0.5)
ser.write(bytearray([5, 1, 2, 3, 4, 5]))
ser.flush()

return_length = ser.read(1)
return_length = int.from_bytes(return_length,byteorder='big') # convert byte to int
if return_length == 0:
    print("Receive no message back.")
else:
    return_message = ser.read(return_length)
    print(list(return_message)) # Without warping return_message in a list, you will print byte array instead.

ser.close()
```
If you have take a moment to understand the code, good on you. You might have some doubt about how everything works, [here is the official documentation of pyserial](https://pyserial.readthedocs.io/en/latest/pyserial_api.html). You might want to read about [Python's bytearray](https://docs.python.org/3.1/library/functions.html#bytearray) too.

But if you have not spend sometimes read the code yourself, I will go through some of it here.

``` python
ser = serial.Serial(port=port_name, baudrate=115200, timeout=0.5)
```

This line of code establish the serial port. The serial port object (ser) serves as the interface between our computer and the Arduino. I use a timeout of 0.5 second since most transmission should take much less than that.

``` python
ser.write(bytearray([5, 1, 2, 3, 4, 5]))
```

As mentioned in the beginning, our message will have 2 field: [message length, message bytes]. In my code, I use one single byte to represent message length (can you figure out the maximum message length?). Therefore, in this case, the actual message I want to send is [1, 2, 3, 4, 5]. If you are familiar with HTTPS protocol, this is like that.

``` python
return_length = ser.read(1)
```
When I send [1, 2, 3, 4, 5] to the Arduino, I expect the Arduino to do something with those data and send back the result. The received message will have the same format with our defined message protocol. Therefore, the return_length is the first byte in the packet received from Arduino. If the packet received has a length of 0, I will raise an error since I expected the received message from Arduino will always have more than one byte.

``` python
return_message = ser.read(return_length)
```

Finally, we read the message with the length _return_length_.

Of course, the code above will not work correctly if the Arduino does not have the following code uploaded:
``` C
int messageLength;
int readLength;
char message[255];

void applyFunction(char a[], int l)
{
  // Array a with a length l
  // Double the value for each element in the array
  for (int i=0; i<l; i++)
  {
    a[i] = a[i]*2;
  }
}

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  Serial.setTimeout(500); // Timeout after 500 ms
}

void loop() {
  // put your main code here, to run repeatedly:
  if (Serial.available())
  {
    messageLength = Serial.read(); // range from 0 to 255
    readLength = Serial.readBytes(message, messageLength);

    if (messageLength != readLength)
    {
      // Message does not arrived, handle error by sending back one single value 0
      // indicate that the return message has the length of 0
      Serial.write((byte)0);      
    }
    else
    {
      applyFunction(message, messageLength);
      // Send back the message
      Serial.write((byte)messageLength);
      Serial.write(message, messageLength);
      Serial.flush(); // Wait until all bytes are sent
    }
  }

}
```

I will let you to figure out what the Arduino does. Can you see what happens when the data arrives on the Arduino side?

Here's a small tip for you if you don't know what port the Arduino connected to. You can find that information in the Arduino IDE (Tools -> Port).

Some programming homework for you to get yourself familiar with serial communication:
1. Can you make a simple text-based interface where the user can input their message length and the message they want to send?
2. Can you try to transmit the following message: [1, 10, 100, 150, 200] (don't forget to include the message length). What is the received message? Is it expected? Why? Can you provide a solution to fix that?