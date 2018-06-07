_**NOTE: June 7, 2018 - This page is no longer maintained, please visit [Maintaining UI-Defined Settings](https://arches.readthedocs.io/en/stable/initial-configuration/#maintaining-ui-defined-settings) in the official documentation.**_

Some Arches settings are handled in the settings.py file, while others are entered through the app UI and stored in the database itself. To make sure that all system settings are retained during development (when you may need to drop and recreate the database), you can save your current settings to a permanent file. Map settings may be the most obvious example of this: you don't want to have to re-enter your Mapbox API key or project extent each time you drop and recreate your database.

_Technically speaking, these settings are stored as a Resource in the database, based on a special Resource Model called Arches System Settings._

Here's how you can retain these settings, using the Mapbox API key as an example:
1. In the app UI, navigate to the System Settings page, and save your Mapbox API key in the Map Settings menu.
2. In a terminal, activate your virtual environment and enter your app directory.
3. Use this command to export the system settings resource from your database:
     
        python manage.py packages -o save_system_settings [-d arches/db/system_settings]

4. An Arches_System_Settings_Local.json file will be saved to the directory indicated. If no directory is indicated the file will be saved to settings.SYSTEM_SETTINGS_LOCAL_PATH.
 
That's all. To test, you can run `python manage.py setup_db` (remember this will drop and recreate your database!), and then navigate to your System Settings page and confirm that your Mapbox API key is there.