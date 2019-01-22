## Introduction to the Project

The goal of the project was to develop services that will make it easier for users to search their favorite concerts. The app allows the viewing of the user’s favorite bands’ concerts and shows the locations where these concerts are located. Along with the venues for concerts, there are also accompanying content that can be viewed before or after the concert. For the service, you need to have an active Facebook social network account through which the application get the needed data on user can be obtained. This document describes the software solution and technology used in the development of the application, describes the architecture of the system as well as gives the instructions for installing and running the application.

## Description of the Software Solution

The application provides a concert recommendation service to the user by using several web sites from which the desired JSON data is downloaded free of charge. These web sites serve as a source of data. This project has used Facebook, Last.fm, and Foursquare pages.

The primary data source is the Facebook social network which is used for people interaction, as well as other users’ content search as well as setting up the user’s content. It also enables Facebook users to develop their own applications based on, user data and social networking information, among other things. The created solution is a registered Facebook application, which gives the token keys to access user profile data. The required data for creating a solution are the performers that the signed-in user likes or follows. The collected data on artists is then saved in JSON format and used by the last.fm social network API in further steps.

Last.fm is a themed social network and online music database. It is used to find music biographies, album list and the most popular songs, similar musicians, concerts etc. In this application the data types used are biography applications, concerts and popular songs of musicians. The most important component extracted from the last.fm database is the upcoming concerts of musicians that contain spatial and temporal components. The spatial component of the concert is used to fetch location details using the Foursqare social network.

When used as a data source, Foursquare is a social network which provides information about the requested locations in accordance to the entered geographic coordinates. In this application, Foursqare is used to retrieve information about the services around the site where the concert is held. With this information, a user sees a list of locations that can be visited before and after the concert.

The data from the social networks is retrieved using the network’s APIs. Facebook information about musicians is downloaded through JavaScript and Facebook JavaScript API. Based on these data, data from last.fm is retrieved using the Java programming language and last.fm Java API. Foursquare Java API is outdated and therefore it is not possible to retrieve that data by Java. For that reason, JavaScript was used, which downloaded the locations around the coordinates of the concerts via the URL.

The concert recommendation algorithm first retrieves the information about the tracked artists on Facebook if they exist. If they do not exist, then the service is not able to provide the user anything because there is no basis to find out the user preferences. If there are data on tracked musicians, the last.fm database is downloaded from which the biographies of the tracked musicians and a list of similar musicians are downloaded to the Java API, and the key tracked musician – similar musicians is saved in the database. If the similar artist exists in the database as a tracked musician the relationship is removed from the database. After that all the concerts of the tracked performers are downloaded. Based on the gathered data, the user can check all the concerts of the artists he follows as well as those of simil artists sorted by the date of the performance.

To use the system to provide the listing of the concerts, the user has to log in to his Facebook account. After that, the user can go to the page where the recommended concerts are saved in a calendar format and can be viewed by month. Clicking on a particular date concert will lead the user to the location of that concert on the map, as well as the display of nearby locations that can be visited before or after the concert. On the page The List of Artists the biographies of all the tracked performers, links to their scheduled concerts and similar musicians can be found. Additionally, it is also possible to search the YouTube content sharing site via the appropriate link. The pages containing similar musicians will get the same view as the artist’s page except that there’s no link to similar musicians. There is a possibility to log out of the application from each page. After each log in, the data is downloaded from the above-mentioned data sources and stored them in the database, while some user data is stored in sessions. Likewise, the user’s session and database content are deleted after log out. It is important to note that the system is designed so that without logging in and session information only the front page can be accessed.

The descriptions of the pages are as follows. The front page and logging in is shown in the Figure 1, before any data from the Facebook social network is loaded.

![](https://i.imgur.com/oo9IzDN.jpg)

Figure 1: Front page before log in

By clicking on the log in button, the data from Facebook and LastFM is downloaded. The page on Figure 2 is then shown. From this page it is possible to access the page shown on Figure 3 which shows the calendar with future concerts month by month.

![](https://i.imgur.com/CjVunuZ.jpg)

Figure 2: Front page after log in

![](https://i.imgur.com/5Y7dEYD.jpg)

Figure 3: Calendar of events

By clicking on an event in the calendar the page shown on Figure 4 is opened. On that screen a map with the concert location is shown as well as the surrounding location which can be visited before and after the concert. The calendar can be modified to show the events by month, week or day.

![](https://i.imgur.com/ZXjugne.jpg)

Figure 4: Page with concert details and a map of surrounding locations

If from the page shown on Figure 2, the List of artists link is clicked, the page shown on Figure 4 is opened containing a list of all the performers that the user follows on his Facebook account. From this page, by clicking the Search YouTube link, a YouTube search with the desired artist’s name is opened in a new tab. By clicking on the link Similar artists, the page shown on Figure 6 is opened which contains similar artists to the one on previous page with the same information. By clicking the link labeled Concerts, a page seen on Figure 7 is opened containing the list of concerts and a map with all the concerts by a particular artist. By clicking the link beneath the concert name it’s possible to access the page shown on Figure 4.

![](https://i.imgur.com/6goBk35.jpg)

Figure 5: Page with the artists the user follows on Facebook

![](https://i.imgur.com/2xeHY0m.jpg)

Figure 6: Page with similar artists

![](https://i.imgur.com/igKiPMq.jpg)

Figure 7: Screen with the list of concerts by the chosen artist

## Program logic

Below is a set of sequential diagrams which describe how the application works. The following are taken as the actors in the diagrams:
- the user 
- the individual servlets within the system
- the database 
- the network browser where the session is stored are taken
- and the individual pages serving as the data source (Facebook and last.fm).

Sequence diagrams are labeled with SD1-SD8 for easier mutual interrogation and for splitting the diagrams.

![](https://i.imgur.com/iJIt42R.png)

Figure 8: User authentication and data fetching

The SD1 Diagram in Figure 8 shows user login in the application, whereby the Facebook Profile (Address and Password) information is entered into the authentication window, after which Facebook session profile data is stored in the browser and will be later used in the smooth runtime of the entire application. Subsequently authentication occurs (automatic, without user) with the last.fm page using the API and the data is collected and saved to the database, after which the start.jsp page opens and the application is ready to use.

The SD2 Diagram in Figure 9 shows how to retrieve a single concert using a calendar. After the user invokes the calendar page, Javascript is used to generate FullCallendar where information about the events is stored in a script. Clicking on a particular event calls the PlaceServlet that displays the location of the concert on the map using the coordinates from the last.fm page, and after communicating with the Foursquare page, the information about the surrounding locations that the user can visit.

![](https://i.imgur.com/aKTRnql.png)

Figure 9: Concerts displayed using the calendar

Figure 10 shows the SD3 sequential diagram that continues from SD1 and serves to retrieve and display the list of musicians on the page singer.jsp. SD4-SD7 continues from this diagram.

![](https://i.imgur.com/KSdfbig.png)

Figure 10: Show the list of artists

Figure 11 shows the SD4 sequential diagram describing the musician’s arrival in case the selected musician has concerts, followed by a list of concerts and a map with all the concerts, after which the user can select a particular concert. A single concert opens like the one in the SD2 diagram.

Figure 12 displays the SD5 diagram showing the same case as that in SD4 with the difference being that the selected performer has no concerts. In this case, a notice is displayed that there are no concerts and an empty map.

![](https://i.imgur.com/9XoYncd.png)
Figure 11: Concerts displayed using a list of artists (concerts are available)

![](https://i.imgur.com/m05J4t8.png)

Figure 12: : Concerts displayed using a list of artists (no concerts available)

Figure 13 shows the SD6 sequential diagram where the concert of similar, recommended artist is. Continued to SD3, the Similar Artist option is selected followed by a list of similar authors. It is then selected in the same way as with the regular composer list and is then equal to the SD4 chart.

![](https://i.imgur.com/wmYpSsS.png)

Figure 13: Concerts displayed using a list of similar artists (concerts available)

Although it is possible for recommended musicians to develop diagrams for cases similar to the SD5 and SD7 charts, this is not necessary because the cases are identical.

Figure 14 shows a sequential SD7 plot that displays search using the previously-created Youtube URL for additional content depending on the selected musician.

![](https://i.imgur.com/xq7us9x.png)

Figure 14: Youtube search service call

![](https://i.imgur.com/60rzNDS.png)

Figure 15: User logout

The last sequential diagram, SD8, is shown in Figure 15 and displays the user’s logout from the system. The user can access this action at any time after authentication. When logging out, session data and data stored in the database are deleted, and the user is presented with the login option.

 
## System architecture and design

![](https://i.imgur.com/4KMC2az.jpg)

Figure 16: System architecture

Figure 16 displays the system architecture. The system behind the ConcertBook application is made in the Java programming language as a Java Servlet web application. The back-end logic is programmed in Java while the front-end is developed with JavaScript, JavaBeans, CSS and HTML. The back-end is sorted within five packages, as shown in Figure 17.

The package which contains the data model used in the application is located in the package hr.fer.dm.mongodb.model. It contains classes Singer, Concert and SimilarSinger. The Singer class represents a single artist and his biography. The SimilarSinger class represents a relation between the followed artist and an artist who performs in a similar style. The Concert class represents the data about a specific concert as well as the name of the performer.

hr.fer.dm.mongodb.listener package contains the class MongoDBContextListener, which is used by MongoDB database. It is initiated with the application run, and terminated when it’s closed.

Package hr.fer.dm.mongodb.dao contains all the methods necessary for storing the data in the MongoDB database, as well as fetching and deleting the data.

SingerApi, ConcertApi and SimilarSingerApi are located In the hr.fer.dm.lastfm package. They are used in retrieving the data from LastFM website and storing them in the classes located in the hr.fer.dm.mongodb.model package. SingerApi is used for retrieving a biography of a single performer from LastFm and transforming Singer class to JSON format, as well as from JSON format to object. SimilarSingerApi is used in order to retrieve similar artist. Lastly, ConcertApi is used to retrieve all scheduled concerts by a selected performer.

The hr.fer.dm.mongodb.servlets package contains all application servlets with own URLs at the time of application. All servlets with the exception of Delete, AuthServlet and Save, after retrieving data from the database, are redirected to JSP files with names similar to servlet titles.

![](https://i.imgur.com/vGX30Cj.png)

Figure 17: Position of the packages on the server

The second part of the front-end application is located within the file ConcertBook2015 in the folders js, css and WEB-INF/pages. All JavaScript files are in the js folder, all CSS files in the css folder, and WEB-INF/pages contains all the jsp files which reference the js and css folders.

## Database description

The MongoDB database is used for the storage of the collections in JSON format. For the needs of this project, the following collections have been constructed within the ConcertBook database: concerts, singers and similarSingers. The collection singers contains names of all performers liked or followed by the user on Facebook. It also contains the data from the artists’ biographies from the LastFM webpage. The collection concerts contains the data about scheduled concerts, such as dates, places and the performer names. This collection is connected to the singers collection through the performer’s name, in order to be able to retrieve all the data about concerts of a specific performer. The similarSingers collection contains the data about the artists similar to those followed or liked by the user on Facebook. This collection contains the key and its value pair PrimarySinger and SecondarySinger which denote the artists paired by similarity. The diagram of the database is shown in the Figure 18.

![](https://i.imgur.com/kPmB8LI.jpg)

Figure 18: Database Diagram

## Description of the technologies used

This chapter presents the technologies used in the development of this product. The application was developed in Eclipse IDE (Integrated Development Environment), runs on Apache Tomcat Server. The data is stored in the MongoDB database. Programming languages used were Java, JavaScript, CSS and HTML.

Open-source Eclipse IDE is used for software development in various programming languages. For the purposes of this project, Java development environment was used.

Java is an object oriented programming language developed by Oracle. In addition, Java Servlet technologies were used for the server-side of the project.

The server Apache Tomcat is an open-source tool made by Apache Software and written in Java. Tomcat implements various Java EE specifications such as Java Servlet, JavaServer Pages (JSP), Java EL and WebSocket. Moreover, it provides HTTP server necessary for running the code in Java.

For data storage, we have used the NoSQL database MongoDB. MongoDB is a document-oriented database which uses JSON format. It is designed in an object-oriented manner, rather than being a key/value type database. It is also an open-source project, written in C and C++ programming languages.

Web-pages of this project are designed in HTML and CSS 3 for content formatting and JavaScript for content manipulation. JQuery, a JavaScript library which improves interaction between JS and other programming languages, was used. In addition to that, we used Bootstrap, a front-end collection of CSS and HTML templates, in order to achieve responsive design.
For generating the calendar, we have used a JQuery extension FullCalendar, which generates adaptable calendars with the help of AJAX. It is easily editable within the CSS template which comes with the extension. More information about the extension can be found at: http://fullcalendar.io/.

In addition to the technologies mention in the above paragraphs, a number of application programming interfaces (APIs) have been used. This includes the GoogleMaps API, the LastFM API and the Forsquare API. By using them, the access to the data and data structures used in creating the web applications was simplified and improved. More about the GoogleMaps API can be found at: https://developers.google.com/maps/documentation, more about the LastFM API can be found at: http://www.last.fm/api, and for more information about the Forsquare API please visit: https://developer.foursquare.com/ 
.

 
## Installation instructions

In order to run the application, the Apache Tomcat server should be installed. Application was tested on Apache Tomcat 7.0.54, which can be downloaded at the following URL: http://tomcat.apache.org/download-70.cgi.

After downloading the ZIP file, it should be unpacked to a folder of user’s choice (e.g. D:\usr\apache-tomcat-7.0.54). This address is referred to as CATALINA_HOME and should be stored as a variable in the Windows OS. In order to store this variable, in the folder where the ZIP file was unpacked (e.g. D:\usr\apache-tomcat-7.0.54) a new file named setenv.bat should be created and placed in the \bin folder (e.g. D:\usr\apache-tomcat-7.0.54\bin). The content of the file should be as shown in the Figure 19.

![](https://i.imgur.com/JFU9oLT.png)

Figure 19: Content of the setenv.bat file necessary for the installation
 
Upon the creation of the formentioned tile, the user variable is stored in the Windows OS.
Next, ConcertBook ZIP file should be unpacked. Figure 20 shows the unzipped content. The folder ConcertBook located within the web folder (see Figure 20) should be then be copied inside the folder webapps, as shown in the Figure 21.

![](https://i.imgur.com/HRgYjy5.png)

Figure 20: Location of the map which contains the ConcertBook folder which should be copied

![](https://i.imgur.com/wIe2vJD.png)

Figure 21: Location of the copy destination for ConcertBook folder

Lastly, user should access the bin folder and run a startup.bat file. That file will start the server which will enable application start with the following URL: http://localhost:8080/ConcertBook2015/start. 
It should be noted that the installation of MongoDB is also necessary for full function of the application. Please use the following instructions: http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/. 
After successfully starting the web application, the user is required to enter their Facebook account information and login. Upon the login, the application will access their user data and retrieve the information.

### Translation of particular expressions from diagrams in Croatian:
* stvori - create
* otvori - open
* prikaži - show
* dohvati - fetch
* pretraži - search
* pokretanje - start
* brisanje - delete
* micanje - move
* korisnik - user
* poslužitelj - server
* preglednik - browser
* glazbenik - musician
* koncerti - concerts
* prozor - window
* podatak - data
* slični - similar
