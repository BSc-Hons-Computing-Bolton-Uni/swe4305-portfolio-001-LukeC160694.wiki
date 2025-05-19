[Home](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-LukeC160694/wiki)

Building both the music streaming application and the student marks and grades system in java was both challenging and rewarding. These projects challenged me to understand and apply object-oriented principles (OOP), managing user input and data structures more efficiently, as well as making me think critically about the software maintainability as well as its quality. 
One main challenge I faced during the development was designing the class structures to adhere to OOP principles more effectively. In the music app, initially I put all functionality into a single class, which soon became unmanageable. Refactoring the code into separate classes, such as song, playlist etc, made me understand the importance of separation and helping the reusability. An example is placing playSong() logic inside the song class helped me understand encapsulation more clearly, instead of just duplicating it in multiple places.
 

In the student marks system, a challenge I faced was the handling of both validation and user interaction. When allowing users to validate marks it was needed that invalid inputs, meaning non-integer values or marks outside the 0-100 range, would not just crash the system or produce incorrect results. I solved this by adding range checks and exception handling to the addOrUpdateModuleMark() method and the scanner input loops. 
 

Something I felt went well was the managing of data using appropriate java collections. This was the case in both projects as I managed to use Araylist and HashMap as these became crucial when managing songs, modules, or marks in these projects. 
An area which could have been improved was my initial testing. For the music app I created black box testing after building the program which led to several edge cases being missed early on. In the future I would look to use a test-driven development (TDD) where I can write tests before the implementation of the functionality. This will ensure a more comprehensive coverage and detection of bugs much sooner.  
However, one area I could have improved was my initial test planning. For the music streaming app, I created black box test cases only after building the program, which led to several edge cases being missed early on. Going forward, I aim to use test-driven development (TDD), where I write tests before implementing the functionality. This will help ensure comprehensive coverage and earlier detection of bugs.

 
Limitations and Useful Extensions


1.    Persistent Storage: Currently neither application can save data between sessions. Being able to implement a file I/O or have database integration would make both systems more useable in a real-world setting. 


2.    Graphical User Interface (GUI): With both programs being console-based it may be intimidating to the non-technical user. Having a simple GUI could vastly improve the user experience.


3.    Authentication and Permissions: for the student marks system a having user login capability that allows different roles to have specific access rights can be a benefit. This would help enhance the security in the future as well as making it more robust for different academic environments. 


4.    Search and Sort Features: students or songs are currently only accessed via IDs or lists. Adding a feature for searching by name, sorting the students by grade, or filtering the different songs by genre type would help to enhance the functionality. 


5.    Automated Grade Reports:  being able to generate reports that summarise a student’s performance or the grade distribution for specific modules would be a useful feature. Being able to export reports such as PDFs or CSV files would add a level of professional utility to the system. 
 

In conclusion, both projects have sharpened my understanding of java, OOP and OOD and user-focused development. Whilst I am happy with the progress I have made I acknowledge that there is room to grow especially in the testing area and user interface design in the future. It has helped me to think for future projects to incorporate things such as persistent storage, and a more rigorous planning and testing strategies. 
 