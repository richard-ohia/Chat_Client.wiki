# Steps taken to step up:
1. Install Wireshark
2. Open App
3. Select network that corresponds to your network connection (how I am connected to the internet)
4. In the capture filter; host 143.47.184.219 and port 5378 (helps let us only capture the connection between chat and server)
5. Start Capturing
6. Run chat-client.py
7. Run basic commands (username, !who, @echobot, !quit)
8. Answer Question
9. Stop capturing

***

# Questions

(a) Which segments perform the TCP connection handshake between client and server? How can you tell?<br/>
* A "segment" refers to a unit of data exchanged between the client and server over a TCP connection. The first three segments perform the TCP connection handshake between client and server. We can tell because, looking in the info column of Wireshark: 
  * We see the first segment has a SYN (Synchronize) packet which is sent by the client to initiate the TCP connection. The SYN flag synchronizes sequence numbers to initiate a TCP connection
  * The SYN-ACK packet is sent by the server in response to the SYN packet. It acknowledges the client's request and sends its own SYN flag.
  * The ACK (Acknowledge) packet is sent by the client to acknowledge the server's SYN-ACK packet.

(b) What are the initial (absolute) sequence numbers of the client and server? Is this expected behavior? Why?<br/>
* The initial (absolute) sequence number of the client is 4268144644 and the initial (absolute) sequence number of the server is 597822772.

(c) Which bytes in the TCP segments represent the chat message data? How can you find out?<br/>
* The chat message data is represented by the last frame of bytes. Using the dropdown on the bottom left, we expanded on the Transmission Control Protocol and after scrolling down we see that the last frame is used to represent chat message data.  


(d) Which flags are used in segments that carry chat messages?<br/>
* PSH (Push)
* ACK (Acknowledge)
* PSH, ACK

(e) Where in the trace are the segments that carry chat messages acknowledged by the TCP protocol? Where are they acknowledged by the application?<br/>
(f) How do the sequence and acknowledgment numbers change during the trace? Is this expected?<br/>
(g) Which segments close the TCP connection? How can you tell?<br/>