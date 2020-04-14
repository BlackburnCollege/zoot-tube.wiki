currently on dev-socket branch.
## Java side:

### Creation a SimpleSocket & Adding Message Handlers:
```
int port = 55443;
//waits for anyone to connect
SimpleSocket socket = new SimpleSocket(port);

socket.addMessageHandler((String message) -> {
            System.out.println("do stuff with message: " + message);
        });
//call addMessageHandler multiple times to add multiple handlers. all will execute in order they are added.
```
### Sending a message
```
//string
boolean messageSucceeded = socket.sendMessage("message here");

//if JSON is desired, string must be already jsonified
boolean messageSucceeded2 = s.sendMessage("{\"key\": \"string value\", \"key2\" : true, \"key3\" : 3.159265}");
```
### Cleanup
This should only be performed when program is finished. The socket should remain open as long as the UI is open.
```
socket.shutdown();
```
## JavaScript Side
### Establish Connection & Setting Message Handler(s)
Note that the connection (creating a new WebSocket) will fail if no one is listening (Java Side SimpleSocket hasn't been create yet or is set to different port).
```
const socket = new WebSocket('ws://localhost:55443'); //replace 55443 with port desired/used java side.
socket.onmessage = (messageWrapper)=>{
   const stringMessage = messageWrapper.data;
   const asJSONObject = JSON.parse(stringMessage);
   console.log("la la la, handling message received.", asJSONObject);
};
//la la la, handling message received. {key: "string value", key2: true, key3: 3.159265}
```
### Sending a message
```
socket.send("message here");

//JSONifying is easy in JavaScript
const anyObjectHere = { date : new Date() };
socket.send(JSON.stringify(anyObjectHere));
```