# Overview

This guide will cover setting up a server to run the SWLOR Neverwinter Nights module on a Windows machine. Please read through all of the information below as set-up can be tricky.

This guide is written assuming you will be using a Windows 10 Pro machine with Docker. If you don't have Pro or higher or don't want to use Docker, you will want to refer to the Linux guide (todo: Write Linux guide ;) )

# Prerequisites

* Windows 10 Pro or higher

# Step 1 - Install Docker

NWNX is a separate application which does not run on Windows at the time of writing. To get around this limitation we use Docker which allows us to run the server as Linux application in a container. I won't go into detail about all that here - if you want to learn more, just google NWNX and Docker.

For our purposes, we simply need to install Docker from here: https://docs.docker.com/docker-for-windows/install/

# Step 2 - Install Microsoft SQL Server 2017 Express

We use Microsoft SQL Server 2017 Express for our database. There are two applications you need to install. The first is the database engine itself and the second is SQL Server Management Tools (SSMS). SSMS is a GUI editor for writing SQL code.

Install SQL Server 2017 here: https://www.microsoft.com/en-us/sql-server/sql-server-downloads  Be sure to select the Express edition. Other versions SHOULD work, but we don't support them.

During the install process you'll be asked to specify a password for the "root" user. You will need this during step 3 so don't forget what you choose!

Install SSMS here: https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-2017


# Step 3 - Configure the Run Script

We have an example run script built which you can just copy and tweak. Download it here: https://github.com/zunath/SWLOR_NWN/blob/master/SWLOR.Game.Server/ServerFiles/docker-windows-startSWLOR.cmd

Copy this script to your NWN directory. By default this is in your "My Documents/Neverwinter Nights" folder. 

Open this script in your favorite text editor. There are four variables you need to set: 

* SQL_SERVER_IP_ADDRESS - Set to the IP address of your SQL server. Usually this is a local IP like 192.168.0.123 but will vary depending on your network.
* SQL_SERVER_USERNAME - Set this to your SQL server username. Usually this will be root
* SQL_SERVER_PASSWORD - Set this to the password you selected during the SQL install.
* SQL_SERVER_DATABASE - This can be specified as anything but we recommend leaving it as swlor

Save the script. **Do not run it yet!**

# Step 4 - Copy Binaries

Download the latest binary releases here: https://github.com/zunath/SWLOR_NWN/releases

Extract these files to the mono folder of where you set up the run script. By default this is your "My Documents/Neverwinter Nights" folder. If the mono folder doesn't exist yet, make it.

# Step 5 - Copy Module, Haks, and TLK

The latest module can be found here: https://github.com/zunath/SWLOR_NWN/blob/2019-06-23/SWLOR.Game.Server/Module/Star%20Wars%20LOR.mod  Extract this to the "modules" folder.

The latest haks and TLK can be found here: https://www.dropbox.com/sh/ckvitqb1k5v07ft/AACHSJdc9MP8qvNm16el-bnWa?dl=0  Extract the hak files to the "hak" folder and the tlk file to the "tlk" folder. Create any folders that are missing.

# Step 6 - Run the server!

You're finally ready to run the server. You should be able to double click the script you made during step 3 and it'll kick off.

The server will automatically build the database and all relevant data. This initialization process can take a while but will speed up in subsequent runs. Please be patient!

When the server is online you should be able to log in.

# Closing

If you encounter any issues during set up please reach out to us on Discord: https://discord.gg/MyQAM6m