# Spark Installation

Let's get started with a quick tutorial on setting up Spark on your local machine. 
There are instructions below on setting up Spark on Windows, Linux, and Max OS X. Before coming to the workshop, please set up Spark on your local machine so we can jump right into coding stuff!

## Installing/Verifying Java Installation:
Download the Java SE development kit for your operating system.

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

### To verify the installation:
On Windows open a Command Prompt or on OS X / Ubuntu open a Terminal and type java -version. You should see something that starts with java version "1.8.0_77".

## Installing Scala:
### On Ubuntu:
    sudo apt-get remove scala-library scala
    sudo wget www.scala-lang.org/files/archive/scala-2.11.4.deb
    sudo dpkg -i scala-2.10.4.deb
    sudo apt-get update
    sudo apt-get install scala
    sudo wget https://bintray.com/artifact/download/sbt/debian/sbt-0.13.6.deb
    sudo dpkg -i sbt-0.13.6.deb 
    sudo apt-get update
    sudo apt-get install sbt

Add the following line to ~/.bashrc file.

    $ export PATH = $PATH:/usr/local/scala/bin

Aftr installation, to verify if scala has been installed correctly, execute the following command:

    $scala -version

On Mac OS:
$ brew update
$ brew install scala
$ brew install sbt

### For Windows:
http://www.scala-lang.org/download/

## Installing the Spark binaries:

### On Windows:

On Windows, you can download the Spark binaries re-compressed to a .rar from here:
https://drive.google.com/open?id=0Bwj0XiamGHUER1ZrVzZQOXh4NFU

The file will now probably be in your Downloads directory. UnRAR it into your working Spark directory.
Open a Command Prompt/Git Bash in Windows.
Change to the spark-1.6.1-bin-hadoop2.6\bin sub directory.
On Windows run pyspark.cmd after setting the necessary environment variables for Java.
On Windows, if you have a window pop up that says Windows Firewall has blocked Java, click Allow Access.
You should know see the pyspark-shell console open up.

### On OS X/Ubuntu:

Download the Spark tarball from the Spark site.
 
http://spark.apache.org/downloads.html

You can choose the latest stable version if you wish (2.0.0 was released on July 26th), but for the purpose of this workshop we will be using Spark version 1.6.1. Select version 1.6.1, “Pre-built for Hadoop 2.6 and later”, and “Select Apache Mirror”. You can then click on the file named “spark-1.6.1-bin-hadoop2.6.tgz” and download it to your computer. Copy the file to your home directory, and unzip them using the following command (change the file name accordingly):

    tar xvf spark-1.6.1-bin-hadoop2.6.tgz
    sudo mv spark-1.6.1-bin-hadoop2.6 /srv/spark

Add the following line to ~/.bashrc file. It means adding the location, where the spark software file are located to the PATH variable.

    export PATH=$PATH:/srv/spark/bin
    export SPARK_HOME=/srv/spark
    export PATH=$SPARK_HOME/bin:$PATH
    export PYTHONPATH=$SPARK_HOME/python/:$PYTHONPATH
    export PYTHONPATH=$SPARK_HOME/python/lib/py4j-0.9-src.zip:$PYTHONPATH

Use the following command for sourcing the ~/.bashrc file.

    $ sudo source ~/.bashrc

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


## Installing Python and Jupyter notebooks
Download the Anaconda Python 2.7 installer for your operating system.

https://www.continuum.io/downloads

When installing, you can use the defaults but make sure the “Add Anaconda to my PATH” option is checked. We recommend installing Python 2.7 for the purpose of this workshop.

### For Linux:
Type the following command to install Anaconda 2.7:

    pip install conda

On Windows open a Command Prompt or on Ubuntu or OS X open a Terminal and type python --version You should see something like Python 2.7.11 :: Anaconda 4.0.0 (64-bit)

To make sure notebooks are working, type jupyter notebook in cmd/terminal/bash. You should have a browser window come up with the jupyter notebook interface in it. To exit, close the browser window and press Ctl-C in the Terminal window to shut down the notebook server.

Clone this workshop repo on your local machine using the following command (Install git first!)

    git clone https://github.com/vikaasa/Spark_Workshop.wiki.git

Move the PySpark_Workshop_Notebook.ipynb to the Spark Workshop directory you created earlier.
Open a Command Prompt in Windows or Terminal in OS X and change to the Spark Workshop directory.
Run the following command:

    jupyter notebook

In the browser window that opens, click on the PySpark_Workshop_Notebook.ipynb file to open it.
Edit the variable spark_home to be the full path to the directory that contains the extracted Spark programs.
Run the cells and make sure you get no errors.

## Installing NLTK

Installation instructions for the NLTK library are given in the following link:
http://www.nltk.org/install.html

After installing nltk, we need to download the required nltk data:
Open the python console, and type:

    import nltk
    nltk.download("stopwords")
