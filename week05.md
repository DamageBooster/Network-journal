# week 05 internet application

## Create Web Pages in OpenWRT
*The files are upladed in images folder*

![web page activity](./images/week05.PNG)<br>
![web page index_page](./images/index.html)<br>
![web page style_page](./images/mystyle.css)<br>
![web page 12256739_page](./images/12256739.html)<br>

## Task3 Capture HTTP Packets

*The HTTP packet captured file(.pcap) in images folder*

![http_packet_capture](./images/http-12256739.pcap)

**ARP table**

![web page activity](./images/week5-task3.png)

## Task4 Analyse HTTP Packet Capture

**a.  For each HTTP request/response, provide a short explanation of: what triggered the request, what
was requested and what was the response.** <br>
<b> Ans: </b> Web browser (192.168.56.1) sends request to the web server (192.168.56.2) to display the index.html <br>
              The server sends back a response with the index.html. <br>
              Browser requested to display the 12256739.html file<br> 
              The server displayed the file <br>
              The browser request to use mystyle.css to server<br>
              server respond with the output.

**b. For the first HTTP request/response, list the five (5) address values that identify the host, transport
protocol and application.** <br>
<b> Ans: </b> The five address values are <br>
Source IP:192.168.56.1 <br>
Source Port: 58444<br>
Destination Port: 80<br>
Destionation IP:192.168.56.2 <br>
Transport protocol: Transmission Control Protocol<br>

**c. When you clicked on the button to show the date and time, did your browser send a request to the
web server? Why or why not?**  <br>
<b> Ans: </b> When clicked on the show date and time button, it did not request the server javascript file executes locally in the browser.<br> So javascript allows us to interact with the websites without sending request to the web server. 

**d. One of the HTTP request/responses was for your newly created web page (e.g., 12345678.html).**
**Draw a packet diagram for the request, and include the following information:**
**- Size, in Bytes, of each header and of the entire HTTP request**
**- Addresses included in each header and/or HTTP request**   <br>
<b>Ans</b> 
![http_packet_diagram](./images/http-packet-Diagram.png)<br>
![http_packet_diagram](./images/http-packet-diagram.drawio)

**e. For the HTTP request from part (d), what is the value of the referrer? What does it identify? How
can web servers use this information?**  <br>
<b> Ans: </b> The referral field refers to which page have your browser come from. When clicked on 12256739.html, it will refer to the index.html file.

**f. For the HTTP request from part (d), what information did the server learn about the web browser 
(e.g., name, version)?**  <br>


**g. What version of HTTP is used and what transport protocol is used?**   <br>
<b> Ans: </b> HTTP 1.0/1.1 is and TCP protocol is used.

**h. A connection-oriented service involves setting up a connection before any data transfer, as well as
acknowledgements that are used to provide reliability. Identify the packets involved in connection
setup (e.g., the packet numbers). How long did it take between the start of connection setup and
the data transfer starting?**   <br>


**i. Identify the acknowledgements. When is an acknowledgement typically sent?**   <br>
<b> Ans: </b> Acknowledgement messages are sent in response to data messages.

## view your cookies

-Cookies are small text files created by websites and stored on a user's device used to remember user preferences, track user behavior, and facilitate website functionality. 
- Cookies can store information like session identifiers, login credentials, and user preferences, allowing websites to recognize and provide a personalized experience to returning visitors.




