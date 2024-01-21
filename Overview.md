# Overview of Excavator-J

The Excavator-J project is an extension of the original `Excavator Project` which tries to get and catalog Personal Information gathered from a user by various Social Media Applications knowingly or sometimes unknowingly. And just like the Excavator, the Excavator-J will traverse a specified Takeout directory, looking for specific JSON and CSV data which it converts into Tabular Data in a SQLite database. Since SQLite is generally used, the tabular data created from the Takeout can be used is a wide variety of applications. 

The Excavator-J though deals solely with the most recent Google Takeout Location History and the Takeout's updated JSON data format. Also, it not only saves Point data from the Location History, but now creates `Linestrings` from the waypoints of the Activity Segment of the Semantic information. With this, Lines as well as Points can be viewed in a mapping application such as QGIS. 

### Java

The original Excavator project was written in the `Rust Programming Language` to create a very robust and very performant application. The downside of this though is that it is necessary to compile the application in every OS and in every computer architecture to produce a native binary (i.e. compile for an Intel cpu based Mac and a M1 cpu Mac). As such, it was decided to re-write the application into the Java programming Language because once a Java Archive (JAR) file containing the application has been created, it will be able to run in any OS and architecture that has a Java Runtime Environment (JRE) installed. 

