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





























