# Spark Installation

Let's get started with a quick tutorial on setting up Spark on your local machine. 
There are instructions below on setting up Spark on Windows, Linux, and Max OS X. Before coming to the workshop, please set up Spark on your local machine so we can jump right into coding stuff!

## Installing/Verifying Java Installation:
Download the Java SE development kit for your operating system.

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

### To verify the installation:
On Windows open a Command Prompt or on OS X / Ubuntu open a Terminal and type java -version. You should see something that starts with java version "1.8.0_77".

## Installing the Spark binaries:

### On Windows:

On Windows, you can download the Spark binaries re-compressed to a .rar from here:
https://drive.google.com/open?id=0Bwj0XiamGHUER1ZrVzZQOXh4NFU

The file will now probably be in your Downloads directory. UnRAR it into your working Spark directory.
Open a Command Prompt/Git Bash in Windows.
Change to the spark-1.6.1-bin-hadoop2.6\bin sub directory.
On Windows run pyspark.cmd after setting the necessary environment variables.
On Windows, if you have a window pop up that says Windows Firewall has blocked Java, click Allow Access.
You should know see the spark-shell console open up.

### On OS X/Ubuntu:

Download the Spark tarball from the Spark site.
 
http://spark.apache.org/downloads.html

You can choose the latest stable version if you wish (2.0.0 was released on July 26th), but for the purpose of this workshop we will be using Spark version 1.6.1. Select version 1.6.1, “Pre-built for Hadoop 2.6 and later”, and “Select Apache Mirror”. You can then click on the file named “spark-1.6.1-bin-hadoop2.6.tgz” and download it to your computer. Copy the file to your home directory, and unzip them using the following command (change the file name accordingly):

    tar xvf spark-1.6.1-bin-hadoop2.6.tgz
    mv spark-1.6.1-bin-hadoop2.6 /usr/local/spark

Add the following line to ~/.bashrc file. It means adding the location, where the spark software file are located to the PATH variable.

    export PATH = $PATH:/usr/local/spark/bin

Use the following command for sourcing the ~/.bashrc file.

    $ source ~/.bashrc

Write the following command for opening Spark shell.

    $spark-shell
If spark is installed successfully then you will find the following output.

    Spark assembly has been built with Hive, including Datanucleus jars on classpath 
    Using Spark's default log4j profile: org/apache/spark/log4j-defaults.properties 
    15/06/04 15:25:22 INFO SecurityManager: Changing view acls to: hadoop 
    15/06/04 15:25:22 INFO SecurityManager: Changing modify acls to: hadoop
    15/06/04 15:25:22 INFO SecurityManager: SecurityManager: authentication disabled;
       ui acls disabled; users with view permissions: Set(hadoop); users with modify permissions: Set(hadoop) 
    15/06/04 15:25:22 INFO HttpServer: Starting HTTP Server 
    15/06/04 15:25:23 INFO Utils: Successfully started service 'HTTP class server' on port 43292. 
    Welcome to 
          ____              __ 
         / __/__  ___ _____/ /__ 
        _\ \/ _ \/ _ `/ __/  '_/ 
       /___/ .__/\_,_/_/ /_/\_\   version 1.4.0 
          /_/  
    		
    Using Scala version 2.10.4 (Java HotSpot(TM) 64-Bit Server VM, Java 1.7.0_71) 
    Type in expressions to have them evaluated. 
    Spark context available as sc  
    scala> 



