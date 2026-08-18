# CS-465-Reflection

# Architecture 

I used a variety of frontend development techniques during this project, such as Express HTML, JavaScript, and a single-page application (SPA). Traditional web pages could be created and rendered on the server side with the help of Express HTML. JavaScript increased interaction and made it possible for the program to react to user input without requiring the server to handle everything. Because the application could update specific sections of the page without requiring the browser to reload the entire website, the SPA technique offered a more dynamic user experience. 

Additionally, the SPA assisted in separating a large portion of the backend work from the presentation layer. The frontend might send calls to the backend API and use the information received to update the interface rather than having the server create each page. This improved the application's responsiveness and gave me a better understanding of how a full stack application's frontend and backend interact. 

Because the application's data could be efficiently represented as documents, the backend employed a NoSQL MongoDB database. MongoDB stores data in an adaptable document-based format that is compatible with JSON-like data and JavaScript. Working with the data across the database, backend, and frontend became simpler as a result. Additionally, MongoDB offered flexibility when dealing with records that can have various fields or structures. 

# Functionality 

JavaScript Object, or JSON JavaScript is a programming language, whereas notation is a data format. Structured data is mainly represented and exchanged using JSON. That data can be created, modified, and processed by JavaScript. Because JSON could be used to transport information between API requests and responses, it linked the frontend and backend in this project. 

For instance, the frontend may send a request to a backend endpoint when it needed data from the database. The request would be processed by the backend, which would then retrieve the relevant data from MongoDB and provide the JSON results. The information might then be shown to the user by the frontend using that JSON data. I now have a better understanding of how the various layers of a full stack application interact thanks to this technique. 

In order to improve the application's efficiency and ease of maintenance, I redesigned code in a number of places during development. I was able to arrange functionality into reusable parts rather than repeating same code in several places. As the project developed, I additionally enhanced the backend capabilities and frontend component structure. The code was easier to read, troubleshoot, and alter thanks to refactoring, which eliminated the need to make the same modification multiple times. 

Reusable UI elements offer a number of advantages. They lessen redundant code, increase program consistency, and facilitate future modifications. If a reusable component needs to be updated, the change can be applied wherever the component is used. Additionally, since functionality does not need to be duplicated on each page, development becomes more efficient. 

# Testing 

Endpoints and methods are crucial components of front-end and back-end communication. GET, POST, PUT, and DELETE are examples of HTTP methods that convey the kind of activity an application wishes to carry out. While POST requests can produce or submit data, GET requests can obtain data. DELETE can remove information, and PUT can update already-existing data. 

An endpoint is a particular URL or path that an application uses to access a certain backend function or resource. An endpoint might enable the frontend to contribute data to the database or retrieve a list of items, for instance. Because the application must appropriately respond to all types of queries and provide the anticipated results, testing these endpoints is crucial. 

API testing is further complicated by security. In this project, authentication was necessary for the administrative part of the application. As a result, testing was not restricted to figuring out whether an endpoint provided accurate data. I also had to take into account if a user had been verified and given permission to utilize protected features. Verifying both successful allowed requests and requests that ought to be denied is necessary when testing secure endpoints. 

Working with authentication made it clear to me that security should not be viewed as a stand-alone function but rather as a component of the entire stack application. An application that works well should safeguard administrative features while yet enabling authorized users to carry out the necessary tasks. 

# Reflection 

I now have a better knowledge of how the various components of a full stack web application interact thanks to this training. I had a solid understanding of individual web development principles before to finishing the project, but going through the complete program improved my comprehension of the interactions between the frontend, backend, database, APIs, authentication, and security. 

Working with both frontend and backend technologies was one of the most useful skills I acquired. Working with JavaScript, Express, MongoDB, REST APIs, JSON, and SPA development gave me more experience. Because problems in one area of the application could impact other areas of the system, I also gained additional knowledge about debugging and troubleshooting. 

Because authentication and protected routes are critical competencies for professional software development, the project's security component was especially beneficial. Additionally, I improved my code organization and refactoring techniques, reusable component creation, and API functionality testing. 

All things considered, CS 465 has made me a more versatile developer. Through my GitHub portfolio, I can showcase the experience I gained from the project to prospective employers. More significantly, it assisted me in gaining useful skills for developing, testing, managing, and protecting full stack apps. These abilities will support my professional growth and increase my marketability as a candidate for jobs involving online and software development. 
