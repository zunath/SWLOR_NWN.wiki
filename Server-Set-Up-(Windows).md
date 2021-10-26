# Overview

This guide will cover setting up a server to run the SWLOR Neverwinter Nights module on a Windows machine. Please read through all of the information below as set-up can be tricky.

This guide is written assuming you will be using a Windows 10 Pro machine with Docker. If you don't have Pro or higher or don't want to use Docker, you will want to refer to the Linux guide (todo: Write Linux guide ;) )

# Prerequisites

* 64 Bit OS. 

# Step 1 - Install Docker

NWNX is a separate application which does not run on Windows at the time of writing. To get around this limitation we use Docker which allows us to run the server as Linux application in a container. I won't go into detail about all that here - if you want to learn more, just google NWNX and Docker.

For our purposes, we simply need to install Docker from here: https://docs.docker.com/docker-for-windows/install/

# Step 2 - Copy Docker files to your NWN directory

There are two files you need to download and copy to your NWN directory: docker-compose.yml and swlor.env. By default, that directory should be your "My Documents/Neverwinter Nights" folder.

These can be found here: https://github.com/zunath/SWLOR_NWN/tree/feature/ffo-rewrite/SWLOR.Game.Server/Docker

# Step 3 - Copy Binaries

Download the latest binary releases here: https://github.com/zunath/SWLOR_NWN/releases/tag/Prerelease-2021-10-26

Extract these files to the "My Documents/Neverwinter Nights/dotnet" folder. If the dotnet folder doesn't exist yet, make it.

# Step 4 - Copy Module, Haks, and TLK

The latest module can be found here: https://github.com/zunath/SWLOR_NWN/blob/feature/ffo-rewrite/Module/Star%20Wars%20LOR.mod  Extract this to the "modules" folder.

The latest haks can be found here: (Choose the Rewrite Haks): https://starwarsnwn.com/downloads  
The TLK can be found here: https://github.com/zunath/SWLOR_Haks/blob/feature/ffo-rewrite/swlor_tlk.tlk

Extract the hak files to the "hak" folder and the tlk file to the "tlk" folder. Create any folders that are missing.

# Step 5 - Run the server!

Open up Docker, head to 'Settings', 'General' and scroll to the bottom. You'll see 'Use Docker Compose V2'. Uncheck this.

You're finally ready to run the server. Open up a command prompt and change the directory (cd) to your NWN directory where you copied the docker-compose.yml and swlor.env files during step 2.

Next, type in "docker-compose up" and wait for a bit. This will spin up the database and game server. The process can be slow, especially the first time you run it. Be patient. Subsequent runs will be quicker.

When the server is online you should be able to log in. The password to connect is the lower-case letter 'r' by default.

# Closing

If you encounter any issues during set up please reach out to us on Discord: https://discord.gg/MyQAM6m