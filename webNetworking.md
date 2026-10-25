# what is the internet 
first lets take a quick look of what is the Internet and what is the difference between the internet and the WWW
https://youtu.be/eHp1l73ztB8?si=sCxrl6-aCvxdy9p5
* the internet is a big infrastructure which is a lot of cables(سلاك) connected with each other.
# who does the internet work in a abstract level.
now we new what is the internet and who does it work and what is the switch and what is the router and the is the modem 
and why do you need them and how does a computer find another computer.
https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/How_does_the_Internet_work
* all the world computer connected with other using a ISP's (in short this is the internet)   
# what is the internet and who does it work (تلخيص الفقرتين الفوق) 
![what is the internet and who does it work photo](images/Screenshot%20from%202025-06-09%2019-45-49.png) 
* in this photo we summarize the internet to be a cable and this cable is used to let the computers to speak to each other 
and to not get confuse to which computer to speak we give each computer a name (ip or a url) so now my computer (client) can speak with the aol or gmail (servers) using that cable 
* now why do my computer called client and the other two computer called servers? the reason for that because the  the servers can directly connected to the cable (the internet) but my computer uses something called isp to get access to the cable (in the future we will took more about the difference between them) //TODO check this chat with chatgpt https://chatgpt.com/share/68471c88-12e4-8006-96fd-cb6ca5e14cda
* what is the difference between the client computer and the server computer 
- the server gives data (response), the client ask for data (request).
- the main difference is that the server is directly connected to the internet which makes the road to it easy, so most of the time the main job for the server is to responds with data to the one's who ask for data, the one's who ask(clients) will find the road easy to get to the server  
- the servers also need to be working 24/7 because it may someone ask for data at any time also servers need to be secure against attacks 
- so why my computer is a client ?? because your computer is hard to access because of the Firewall for my computer and my network Firewall this does not let all the requests get to my computer and my computer can't work all the time and has a weak hardware  and most of the time my computer needs data so he will send the requests.
- but also i can make my computer a server using tools like (python http.server), and you need to configured in a way that let other computers access you (remove the things that protect you).
* the photo is from this video https://youtu.be/7_LPdttKXPc?si=pD11btJ1PHs88i8L.
# The difference between web page, website, web server, and search engine and who does the web work in deep
* what is the browser job?
- Retrieves documents (usually over the internet, using URLs like https://example.com).
- Parses and renders those documents to display them to the user.
- Supports many types of content, but is mainly designed to render HTML documents (web pages).
* what is a web page?
A web page is a document written mainly in HTML (HyperText Markup Language).
* then if the browser job is to get a documents and render them then the browser can get a web page and render them because the web page is a html document.
* what is website?
- a website is a collection of related web pages.
* what is the web server?
- the web server is the program that the browser get the documents from.
- so the web server main job is to handle a browser request, and to do so the server(at the end everything is a process and even the server is a process)needs to has the ability to listen for requests so the server need to be build using tools that give it the ability to listen for requests  
- you can use these tools to build a program with the ability to listen for a requests 
   - Apache HTTP Server, Nginx, Node.js with Express, Python’s Flask/Django.
* what now ?
- so now we have a server that can listen to requests and we have a browser that can make the the request what do you need else 
- first we need the internet that give us access to the cable.
- to make the connection and for that we will use the TCP/IP the TCP/IP will make the connection between the client and the server for us.  
- now the connection is done and now they can speak with each other but what to speak ?? that is the application layer job so if the application layer was a uses http protocol (browser) so they will use a http request and response and they will send and resive  html files
- recurses
    - https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works#clients_and_servers
    - https://youtu.be/w5-0iBRCQvA?si=TUgeD47iHoIc9sJm
# packet
## ![two computers speak to each other](images/Screenshot%20from%202025-06-16%2013-01-51.png)
* now we knew that if we want to computers to take to each other we just need the to computers to be connected to each other via cable and now we can send the data through that cable and there is no need for a ip or even a packet idea 
## ![alot of computers speak to each other](images/Screenshot%20from%202025-06-16%2013-07-38.png)
* but now what if want alot of computers to take to each other lets say 5 computers now we need a (n * n - 1) cable to  connect all of them togather and this is a vary bad idea if i want to make the internet(alot of computers). 
## ![alot of computers speak to each other](images/Screenshot%20from%202025-06-16%2013-13-27.png)
* but what if there is a thing that his only job is to set between all the computers and made sure that a data from the sender computer is get to the target computer 
- but can the thing that between the computers to new which data for how ??? he can't know because all the computers connected to him he dont now where to go with the data sooo here comes the perfict solution of this problem and it is the packetttt
- now inested of just sending the row data now we want to send the data and send with it the name of the computer the i want to send the data to the now the computer that in the middle now can send the data to the right computer. 
- from now on we will use the packets to make the internet work and the packet is a data with meta data so the data can get to the target using this meta data.
- and there are a lot of things that can get added to the packet not just the name of the target computer(ip), to add the ip of a target computer to a packet we will use the ip protocol and a lot of other protocols that can be added to packet to make the internet better. 
- the tcp protocol can be used to add to the packet a meta data to the packet to tell the target computer about the idea of the connetion that i want to make with him
* now inested of using a lot of cables to make the internet work they decided to make the a lot of things that work betweeb the sender and the target and they are called (switches and routers). 
* now after we knew the the packet is the soultion if alot of cables problem what should this contain
- first the for sure will contain the destination ip so the switches and routers can do there work 
- also a byte that his main poupose is to spicify what is the protocol used(in the next section we will take about protocols).
* to learn more about the ip which this playlist https://youtu.be/5WfiTHiU4x8?si=hBvTov0dVnmdx0nr 
- recurses
   - https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/How_does_the_Internet_work
   - this podcast start at (8:30) https://twit.tv/shows/security-now/episodes/25?autostart=false
# protocols
* befor we start you have to know that there could be more than one thing that waiting for data in a computer like more than one app(i am whaching a moive and lisning to musice at the same time) but these will be a problem and it will be solved using ports.
* now lets say that after the packet get to the other computer using the routers and the other computer resives the packet and now he can take the data and that's it 
why do i need a protocol the problem here that the computer don't know for how to give the data because there are more than one app in the computer waiting for data.
* here comes the idea of a potocol byte in the packet 
- when you there are a byte protocol in a packet that mean that after the byte will be a port number.
- the port number main poupose is to tell the computer for which app is this data for.  
* now we need to new that always with the protocol byte  comes with a port number after it.
* but do we need the byte protocol why not just the port number? because the protocol byte has also a purpose
- let's say that i am using two app and these to apps serive a diffreace purposes the first app that i am using is a online shoting game and the is a youtube video
* now lets say that the video data get to the computer and the computer gives it to the youtube with no problem using the port number  
- but what if the first 10 packets get to the computer but the 11 packet get lost in the road what to do now without the protocol byte there is noting that we can do
- but using the protocol byte and but in it the value 6 (tcp) thats tells the computer when he resicevs the packet and sees protocol byte is 6 (tcp) then the computer
will uses tcp handler in that packet befor he gives the data for the app so the tcp handle will check if there is any error (using some bytes in the packet the meant for error checking) and if there is no errors the packet will go to the app 
- there are another value that can be butted in the the protocol byte and it is 17 and the computer will call the udp handler and this handler will do another type of erro checking and so on.
* now we know that the the purpose of the protocol type is only for calling there handler and this handler will do the job to check if there is any problem in the packet 
# application protocol(http)
* after the packet get to the app that needs the data now we need nothing else. 
* but wait how will the data look like when it get to the computer ???
- it will look in the same way the sender send it (if the sender send "hello word" the resiver will get "hello word" no more on less) but for sure the data will in a certine format that the app will understand the data and use it correctly. 
- let's say for example that i want to build a app the shows a red screen if anyone in the internet send me a one and a blow if they sent 0.
- now if i sent the for this app a data using TCP/IP and the tcp handler check the data and find no error so he sent the data for the app (port) and my app finaly resives the data now my app want to use the data now he will **check if the data is 1 the app will be red and if 0 will be blow**.
- this is the application protocol a thing or check that the app do for the data so the app knew what does the sender mean by what he sent in short the application protocol is a set of rules the app uses to check what does the sender mean and the sender also should follow the rules so the app understand him. 
* and that's it, it is just and good formating for the data so the sender and the receiver understand each other. 
* http protocol is the rules that the web server (the sender) and the browser (receivre app) using to send the data between each other, for deep understanding to http prtocol check this book, https://launchschool.com/books/http.
* but also i have to mention that HTTP is actually a general-purpose protocol for transferring any kind of data over the internet! not only for web pages. but HTTP is commonly used for web pages with HTML, CSS, JS..
HTTP Request:
├── Request Line:   GET /repo. git/info/refs HTTP/1.1
├── Headers: 
│   ├── Host: github.com
│   ├── User-Agent: git/2.39.0
│   └── Content-Type: text/html or application/x-git-upload-pack-request
└── Body:  (optional, can be any data)

HTTP Response:
├── Status Line: HTTP/1.1 200 OK
├── Headers: 
│   ├── Content-Type: text/html or application/x-git-upload-pack-result
│   └── Content-Length: 12345
└── Body: (can be any kind of data not only html files maybe json, xml, images, videos git data and so on)
so right the http application protocol is mostly used to send html files in the response body but it can also be used to send other types of data even the git data.




after the OS called the TCP handler and the handler did his job the OS send the final data to the proccess that has the port number 
and the server will resivse this the stream byte and handle it using a protocol (http protocal)
the OS may send the steam of data to a http server the http server will take that data and check if it is a (GET/POST) and act according to that mubye also the sever will uses a extarnal file to know how to handle that data stream and if in the file there are a rule like (the the sttp requsre is from someone called moha do handle it) and he will act like what rules in that file are.


server process : is a program that runs forever in the background, listening on a specific port (IP Address), waiting for other programs to send it instructions (SQL) over a TCP/IP connection.

# what is A web server (nginx, appachi).
* fist of all let's remmber what is happening when i uses the web.
   - there should be a clint (a proccess thats needs data) in the web the clint is the browser (a proccess that wants data(html, css, js)) 
   - to get the date first there should be a server (a proccess that gives data) and the clint needs to send a requst for that data so the server give it to him.
   - now the server should be a proccess that can listen for requsrts and give data when there is a requst.
   - also the there should be a way for the clint and the server to speak with each other and this is done using the internet and the TCP/IP protocal.
   - also should be a way for the clint and the server to understand each other and this is done using the http protocal.
   - now we can say that a web server is a proccess that can listen for http requsrts from a clint and give the clint the data that he needs using the internet and the TCP/IP protocal.
* now we have knowen that there should be a server that can listen for requsrts and give data.
   - so now we can create a proccess that can do that using any programming language like c, c++, python, js, ruby and so on.
   - but the problem here that creating a server from scratch is a hard job and there are a lot of things that you need to take care of like (security, handeling a lot of requsrts at the same time, logging, and so on) and also there are a tools that can help you to create a server.
* first what is nginx and appachi?
   - these are programs that you can install in your computer and these programs will give you a server that can listen for http requsrts and give data to the clint. (take a requset and give a response) also these programs have a lot of features.
   - so if i have a website and i want to make it live in the internet i can use these programs to make my website live. 
   - so if you want to make a website live in the internet you need to have a server program like nginx or appachi to make your website live in the internet (using some configuration).
   - but the problem here that these programs can only give you a static website (html, css, js) files.
   - they are called Gatekeepers because they are the first line of defense against incoming traffic to your web application. They help protect your application from various types of attacks and unauthorized access.
* now what if i want to make a dynamic website (a website that can change according to the user input(the data that came with the requst))  
   - for that i need to have a backend server (the Brains) so the gatekeeper will send the requst to the brains and the brains will do his job (the static files + the dynamic data) and send it back to the gatekeeper and the gatekeeper will send it to the clint.
   - the brains can be built using any programming language like (python, js, ruby, php, java and so on) and there are a lot of frameworks that can help you to build the brains like (django, flask, express, ruby on rails, laravel and so on). and there main job is to handel the logic of the website and to get the data from the database and send it to the gatekeeper.
* so most of the time there should be a clint and a gatekeeper and a brains to make a dynamic website work in the internet. the clint sends the requst to the gatekeeper and the gatekeeper handles the static files and send the dynamic requst to the brains and the brains handel the logic and get the data from the database and send it back to the gatekeeper and the gatekeeper send it back to the clint.(don't forget that also the brains need to listen for requsrts from the gatekeeper).