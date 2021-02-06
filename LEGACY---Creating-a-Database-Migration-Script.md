The server has a process by which it applies all database changes. This migration process happens first every time you load the server. If you're making changes to the database, you MUST write a migration script or else things won't be in sync.

Step by step process for adding a new migration script:

1.) Open the Data/Migrations folder. It should appear like this:

![](https://cdn.discordapp.com/attachments/517914785996603402/545655763536707595/fGCDsUm.png)


2.) Right click on the Migrations folder and choose "Add -> New Item".

3.) Select the "General" tab on the left hand side. Scroll down and select "Text File". Enter in the name of the SQL file. This should follow the format of "yyyy-mm-dd.v.sql" where y is "year", m is "month', d is "day", and v is the migration version *FOR THAT DAY*. For example, the first migration script of the day would be: "2019-02-14.1.sql" and the second would be "2019-02-14.2.sql" and so on. Use UTC dates when determining the time.

![](https://cdn.discordapp.com/attachments/517914785996603402/545656572546908160/unknown.png)

4.) Open the new SQL file you created and paste in the changes you want to apply. Save the file.

![](https://cdn.discordapp.com/attachments/517914785996603402/545656880454959115/unknown.png)

5.) Right click the SQL file in the solution explorer and select "Properties". Change the "Build Action" from "Content" to "Embedded Resource".

![](https://cdn.discordapp.com/attachments/517914785996603402/545657315223797790/MigrationFolder.png)

6.) Rebuild the solution and run the server. If everything worked well you should see this message in the log.

![](https://cdn.discordapp.com/attachments/517914785996603402/545658152104755224/MigrationFolder.png)