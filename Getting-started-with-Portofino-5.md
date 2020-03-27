# Objectives

At the end of this tutorial, we'll have a running Portofino application connected to a SQL database.

Note n° 1: this tutorial is targeted at beginners. Experienced Java developers who use an IDE and Maven might still want to follow along with this, to quickly get a glimpse of what Portofino is about, but their development setup will be quite different. We'll cover that in other tutorials.

Note n° 2: most applications built with Portofino work by connecting to one or more relational databases. However, it's not a requirement. We can build a Portofino application with a NoSQL store or with no persistence at all, even if we'll miss out on some of its key features, in particular, the built-in persistence with Hibernate and the CRUD page. These, however, are out of the scope of this tutorial.

## Prerequisite: Java installation

First, let's ensure that Java 8+ (JRE or JDK) is installed on our system. We can check it by typing at a command prompt:

```
java -version
```

We should get back something along the lines of:

```
java version "1.8.0_171"
Java(TM) SE Runtime Environment (build 1.8.0_171-b11)
Java HotSpot(TM) 64-Bit Server VM (build 25.171-b11, mixed mode)
```

Note that Java 8 is the minimum supported release, but it's quite old, and the long-term supported Java 11 is recommended.

## Install Portofino

First, let's download it from SourceForge using the button below.
[![Download Portofino](https://a.fsdn.com/con/app/sf-download-button)](https://sourceforge.net/projects/portofino/files/latest/download)

We should have downloaded a file named portofino-5.1.0.zip. Note that 5.1.0 is the latest version at the time of writing, but a new version might be available now. Let's simply extract the archive to a place of our choice. It's better to avoid paths with spaces in them, if possible.

This is the layout of the extracted package:

![portofino-5.x.y/apache-tomcat-9.z/webapps/ROOT.war](https://raw.githubusercontent.com/wiki/ManyDesigns/Portofino/images/getting-started/package-layout.png)

It's a basic Apache Tomcat installation with the Portofino all-in-one webapp pre-installed and JDBC drivers for major open-source database systems available.

## Optional: install additional JDBC drivers

To connect to certain commercial database systems such as Oracle, we need to add the corresponding JDBC driver to the `lib` directory of Tomcat. Each database vendor has their drivers and licenses. If you have trouble connecting to a certain database or find that it's not supported by Portofino, please write to the [mailing list](https://groups.google.com/forum/#!forum/manydesigns-portofino).

## Start Tomcat

Let's locate the file `portofino-5.x.y/apache-tomcat-9.z/bin/startup.sh` (on Linux/OSX; on Windows, it's `startup.bat`) and execute it by double-clicking on it.

Tomcat should start writing to the logfile `portofino-5.x.y/apache-tomcat-9.z/logs/catalina.out`. We can make sure that Tomcat has started by looking for a line containing `... INFO [main] org.apache.catalina.startup.Catalina.start Server startup in ...`; however, it should take just a few seconds to start up.

Note: on Windows, the log file is saved elsewhere. Please consult the Tomcat documentation.

## Sign in

Point your browser to the following URL: http://localhost:8080/

![A detail of the Chrome browser's navigation bar with the URL http://localhost:8080/](https://portofino.manydesigns.com/en/download?viewAttachment=&id=9lw88xim4rpysxmyzrxv5ndj7)

Click on the "Sign In" link in the top right corner and use "admin" both as the username and the password.

![The "Sign In" Link](https://raw.githubusercontent.com/wiki/ManyDesigns/Portofino/images/getting-started/sign-in.png)

## Run the Wizard

We'll now use the wizard to connect to a database and create some CRUD pages for our tables.

![The "run the wizard" Link in the starting page of a new Portofino application](https://raw.githubusercontent.com/wiki/ManyDesigns/Portofino/images/getting-started/wizard-link.png)

Let's click on the "run the wizard" link.

### Wizard step 1

Enter the following information:

 * connection type: leave JDBC selected
 * a database name of your choice
 * the JDBC driver (select from the picklist)
 * the connection URL
 * the connection username
 * the connection password

Click on "Next".

If there is a connection error, an error message will be presented and we'll be able to correct any mistakes.

If the connection is successful, Portofino will read the structure of the database and proceed with the next step.

## Next steps

We're still writing this document. In the meantime, you can continue over at [the classic download page for Portofino 4](https://portofino.manydesigns.com/en/download), from "Wizard step 2" onwards. The steps are similar, even if the UI has changed.