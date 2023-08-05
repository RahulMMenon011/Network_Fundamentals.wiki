1. Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?

Version of http is 1.1

![http ver](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/8b3d970c-c44b-4ccf-b59d-d312511cf1ca)

2.What languages (if any) do your browser indicate that it can accept to the server?

Languages en-US

![Screenshot 2023-08-04 213037](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/7dbe61e8-0c3e-4ee4-b5b3-76b93ad3db6d)

3. What is the IP address of your computer? Of the gaia.cs.umass.edu server? 

![Screenshot 2023-08-04 213318](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/bb800e26-4523-4b2d-8b83-07070ba49647)

![Screenshot 2023-08-04 213843](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/2e1f568c-e515-43ac-94de-8eb88d51a438)

4. What is the status code returned from the server to your browser?

![Screenshot 2023-08-04 225230](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/d054cf2b-0804-438b-b823-a1b7d0dbcdd3)

5. When was the HTML file that you are retrieving last modified at the server?

![Screenshot 2023-08-04 225325](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/07abfd40-2cea-43d8-b7bf-776167c9ec9e)

6. How many bytes of content are being returned to your browser?

![Screenshot 2023-08-04 225425](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/af9849fa-f0c8-4eb1-a548-eaad7178dede)

7.By inspecting the raw data in the packet content window, do you see any headers within the data 
that are not displayed in the packet-listing window? If so, name one.

No

8.Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an 
“IF-MODIFIED-SINCE” line in the HTTP GET?

No there is no IF-MODIFIED-SINCE in the HTTP GET

9.Inspect the contents of the server response. Did the server explicitly return the contents of the 
file? How can you tell? 

The server did explicitly return the contents.

![Screenshot 2023-08-05 212054](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/f79e818d-465d-47c7-b44b-56e8dba1d0f3)

10.Now inspect the contents of the second HTTP GET request from your browser to the server. Do 
you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? What information follows the “IF-MODIFIED-SINCE:” header?

Yes, in the second GET request there is an IF-MODIFIED-SINCE line

![Screenshot 2023-08-05 212913](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/61e02d62-3d1c-4256-84e4-0af1b73dd3c2)

11.What is the HTTP status code and phrase returned from the server in response to this second 
HTTP GET? Did the server explicitly return the file’s contents? Explain.

Status code is 304 not modified,server did not return the content explicitly.

![Screenshot 2023-08-05 213224](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/14e4fa2f-caa3-4cf0-a174-285e421112fc)

12.How many HTTP GET request messages did your browser send? Which packet number in the 
trace contains the GET message for the Bill or Rights? 

My browser sent only 1 HTTP GET request, the packet number was 300.

![Screenshot 2023-08-05 221406](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/06e51497-f9f6-482a-9bf9-75b347efd2bd)

13.Which packet number in the trace contains the status code and phrase associated with the 
response to the HTTP GET request? 

Packet 315 contains the status code and the phrase.

14.What is the status code and phrase in the response?

Status code is 200 and response phrase is OK.

15.How many data-containing TCP segments were needed to carry the single HTTP response and 
the text of the Bill of Rights?

2 TCP Segments

![Screenshot 2023-08-05 222456](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/30b4d68d-c67c-422b-bb34-5ced2297ae27)

16.What is the server’s response (status code and phrase) in response to the initial HTTP GET 
message from your browser?

Status code is 401,resoonse is unauthorized acess.

![Screenshot 2023-08-05 225203](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/4375d383-e329-4bb7-9645-972f5c231436)

17.When your browser sends the HTTP GET message for the second time, what new field is included 
in the HTTP GET message?

![Screenshot 2023-08-05 225059](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/0b77e0db-5874-4271-9025-b02f0cd13ecf)







































