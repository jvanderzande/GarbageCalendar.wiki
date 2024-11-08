# Testing / Debugging

In case you have issues with your setup you can do the following steps described below.  
When you still can't figure out the issue you have, you can also zip up the below defined **log & data** files and your **garbagecalendarconfig.lua** file and Email them to my GitHub Email address so I can check what is happening. :) 

1. ### Check first your logfiles.
   
   * Check these files exist in the directory your defined in garbagecalendarconfig.lua in variable **datafilepath** whether they exist and/or contain errors:  
     * **garbagecalendar_*\*modulename\**.data** => the file containing the result of the webupdate process by the module.
     * **garbagecalendar_*\*modulename\**_run.log** => log of the last time the script was ran
     * **garbagecalendar_*\*modulename\**_run_update.log** => log of the last time the script ran the update process in foreground
     * **garbagecalendar_*\*modulename\**_run_webupdate_background.log** => log of the background webupdate process.
     * **garbagecalendar_*\*modulename\**_run_webupdate.log** => log of foreground process that shelled the background webupdate process.

   * In case any of these is missing:
     * Check the **domoticz log** for any errors.
     * Check your directory name and the security/access for this directory, in case the files do not exist.
     * Set any/all of these debugging options to true to test the specified part of the logic:

      ```lua
      -- Switch on mydebug in case of issues and initially and check the domoticz log for any issues or missing
      -- set to true or false
      mydebug = false            -- run the script as it normally does when any of the scheduled times is the current time  
      testdataload = false       -- run the web update module in the foreground with each run for debugging.  
      testdataloadbatch = false  -- run the web update module in the background with each run for debugging. (testdataload takes presedence)  
      testnotification = false   -- trigger a test notification each run for the first record for testing the notification system  
      ```

     * Also check  **garbage.*\*modulename\**data** for valid table information looking like this format:

     ```lua
     return {
     -- Table: {1}
     {
        {2},
        {3},
     },
     -- Table: {2}
     {
        ["garbagetype"]="pmd",
        ["wdesc"]="Plastic, Metalen en Drankkartons",
        ["garbagedate"]="2020-02-11",
     },
     -- Table: {3}
     {
        ["garbagetype"]="gft",
        ["wdesc"]="Groente, Fruit en Tuinafval",
        ["garbagedate"]="2020-02-13",
     },
     }
     ```

2. ### Raspberry PI with Debian Buster+

   The default for tls is changed to TLSv1.2 which could give some issue on some sites not supporting this version yet. In case there is an issue retrieving the data for your GarbageCalender you could try updating file **/etc/ssl/openssl.cnf** to:

   ```ini
   [system_default_sect]
   #MinProtocol = TLSv1.2
   MinProtocol = TLSv1.0
   ```

   .. and reboot the system to activate this setting.

3. ### When the datafile is available and looking good, then check the LOG files in detail
   
   **garbagecalendar_*\*modulename\**_run.log** ,  **garbagecalendar_*\*modulename\**_run__update.log** and **Domoticz log** for any messages in case the text devices isn't updated. Normally it should say something like this in case the new text is the same as the current text (Domoticz text device will still be updated so you can see that the script has ran)

   ```log
   : ==> found schedule:Plastic, Metalen en Drankkartons: Din 11 feb ; Groente, Fruit en Tuinafval: Don 13 feb ; Plastic, Metalen en Drankkartons: Din 18 feb ;
   : No updated text for TxtDevice.
   ```

   ... and this when there is a update to be made for the text device:

   ```log
   : ==> found schedule:Plastic, Metalen en Drankkartons: Din 11 feb ; Groente, Fruit en Tuinafval: Don 13 feb ; Plastic, Metalen en Drankkartons: Din 18 feb ;
   : Update device from:
   Groente, Fruit en Tuinafval: Don 6 feb
   Plastic, Metalen en Drankkartons: Din 11 feb
   Groente, Fruit en Tuinafval: Don 13 feb
   replace with:
   Plastic, Metalen en Drankkartons: Din 11 feb
   Groente, Fruit en Tuinafval: Don 13 feb
   Plastic, Metalen en Drankkartons: Din 18 feb
   ```

   When the Domoticz device name is invalid you see something like this:

   ```txt
   : Error: Couldn't get the current data of Domoticz text device: Container
   ```

4. ### Notification issues

   1. Ensure a record for each garbagetype is added to the garbagetype_cfg table. The log will contain a Warning section when you are missing any record in this table. (see Setup page section 4.iv)
   2. Ensure you defined an appropriate notification service configured and tested in Domoticz, as defined in Setup paragraph 5.
   3. Switch testnotification on to force the testing of the notifications for the first type each minute:

   ```lua
      testnotification = false  -- (true/false) -- this will trigger a test notification for the first record for testing the notification system
   ```

additional checking steps will be added as people start using it and issues are encountered. :-)
