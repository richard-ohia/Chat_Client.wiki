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
* A "segment" refers to a unit of data exchanged between the client and server over a TCP connection. The first three segments perform the TCP connection handshake between client and server. We can tell because, looking in the info column of Wireshark for the flags: 
  * SYN (Synchronize) packet which is sent by the client to initiate the TCP connection. The SYN flag synchronizes sequence numbers to initiate a TCP connection
  * SYN-ACK packet is sent by the server in response to the SYN packet. It acknowledges the client's request and sends its own SYN flag.
  * ACK (Acknowledge) packet is sent by the client to acknowledge the server's SYN-ACK packet.

(b) What are the initial (absolute) sequence numbers of the client and server? Is this expected behavior? Why?<br/>
* The initial (absolute) sequence number of the client is 4268144644 and the initial (absolute) sequence number of the server is 597822772. The initial (absolute) sequence numbers of the client and server in a TCP connection are arbitrary numbers chosen by each side independently during handshake. One reason we feel that this behavior is expected is because of security reasons, by randomizing the initial sequence numbers, an element of unpredictability is added which helps protect against potential security threats.

(c) Which bytes in the TCP segments represent the chat message data? How can you find out?<br/>
* The chat message data is represented by the last frame of bytes and is the TCP segment length. Using the packet details on the bottom left of the Wireshark application, we are able to see that when the chat message is a part of the segment, it is the last block of bytes in the data.  


(d) Which flags are used in segments that carry chat messages?<br/>
* PSH (Push)
* ACK (Acknowledge)

(e) Where in the trace are the segments that carry chat messages acknowledged by the TCP protocol? Where are they acknowledged by the application?<br/>
* In the TCP protocol, we see that a chat message is acknowledge when we see the PSH followed by the ACK flag.
* In the application, we see that a chat message is acknowledge when we receive one of our output messages.

![Output to String](https://github.com/richard-ohia/Chat_Client/blob/7fef9eaa4a53c917d99386a8890492b0106c9848/output_text.png)

(f) How do the sequence and acknowledgment numbers change during the trace? Is this expected?<br/>
* During the TCP three-way handshake, the initial sequence numbers are exchanged. After multiple runs, we believe the (absolute/raw) sequence number of the first segment sent by the sender (client) is an arbitrary value, while the (raw) acknowledgment number in the segment sent by the receiver (server) is set to the initial sequence number incremented by 1. To complete the handshake, the third segment's sequence number is the initial sequence number incremented by 1 and the acknowledgment number is the receiver's initial sequence number incremented by 1. 
* Following the initial handshake, each segment after that, incremented the initial client and server sequences by the relative sequence number and relative acknowledgment number of previous segment.
* This is expected because it provides us with reliable data delivery and synchronization between client and server. Analyzing the sequence and acknowledgment numbers in a TCP trace can help identify issues such as packet loss, out-of-order deliver which helps us with troubleshooting and getting a deeper understanding of the network behavior.

(g) Which segments close the TCP connection? How can you tell?<br/>
* In our example, the last three segments close the TCP connection. We are able to tell by looking for the FIN (Finish) and ACK (Acknowledgment) flags.
   * The FIN flag is set in a segment to initiate the close of the TCP connection.
   * The ACK flag is used to acknowledge the receipt of the FIN segment.
