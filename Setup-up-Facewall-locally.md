# Setup up Facewall locally

This page will walk you through the method to deploy the Facewall application locally.

## Instructions for Ubuntu (Linux):

Prequisites:
	Java 1.8 (1.7 also works)
		sudo add-apt-repository ppa:webupd8team/java
		sudo apt-get update
		sudo apt-get install oracle-java8-installer

	Neo4j 1.9.8
		Download tar.gz from: http://info.neotechnology.com/download-thanks.html?edition=community&release=1.9.8&flavour=unix&_ga=1.240594304.2066794311.1414429136
		Untar to a convenient location.
		add to .bashrc: 'export PATH=/neo4jFolderLocation/neo4j-community-1.9.8/bin:$PATH'
		logout and log back in.

	gvm (gradle 1.10)
		curl -s get.gvmtool.net | bash
		gvm install gradle 1.10

	git
		sudo apt-get install git

Setup cmds:
	git clone https://github.com/tcable/facewall.git
	Navigate to project directory.
	gradle startPopDb tomcatRunWar
	open a browser and navigate to http://localhost:9000/facewall

Hurray, your face is now on a wall! Well done....


Meanwhile, somewhere in Redmond.....

## Windows instructions:
Follow Instructions to get up and running: 

FOR WINDOWS:

###	JDK 7 .
*	Download → http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html .
*	Run .exe file and install appropriate version (32-bit/64-bit) .
*	Follow through install wizard.

###	Neo4j .
*	Download Neo4j 1.9.8 (zip) at http://neo4j.com/download/other-releases/ .
*	Extract folder to program files.
*	Open unzipped neo4j-community-1.9.8 folder in program files .
*	Right click on address bar → copy address as text.
*	Open control panel → system → advanced system settings.
*	Open environment variables.
*	Scroll down system variables and find “path” → double click (edit system variable box appears.) .
*	Add a “;” to the end of the current variable value → paste the address bar you copied for the location of Neo4j files. 
*	Make sure at the end of each path before the “;” that “\bin” is written.
*	Click ok, ok and ok again.
*  Start menu → cmd → right click and open as administrator.
*  type "neo4j install". 
*  After install is complete type "neo4j status"
*  If "RUNNING" appears then neo4j has been successfully installed.

###	IntelliJ.
*	https://www.jetbrains.com/idea/download/ → download intelliJ community edition.
*	Open and run the .exe file. 
*	Follow through the setup wizard and install.

###	GIT.
*	Download GIT → http://git-scm.com/downloads .
*	Run .exe file and install.
*	Follow through the wizard and click option for “Use Git from the Windows Command Prompt".

###	Java SE Runtime Environment 7.
*	Ensure you have this version of Java, if not then download it here http://www.oracle.com/technetwork/java/javase/downloads/java-se-jre-7-download-432155.html .
	Run .exe file and install using wizard.

###	Startup. 
*	Run Neo4j → open as administrator (used powershell, right click and click open as administrator) in command box type “neo4j start”. 
*	In command prompt, type “cd..” till you push back to just windows.
*	Then type the path to where you want to run the application from. Eg “cd .\Users\ckang1\Documents\Facewall”.
*	Once you have accessed this type “git clone https://github.com/tomh235/facewall.git”.
*	Deploy the application on a local Tomcat server by typing “gradle tomcatRunwar”. 
*	It can then be accessed on “localhost:9000/facewall”
*	Open the project in IntelliJ, and run “insertFixturesUltility” to produce the database with the test data. 