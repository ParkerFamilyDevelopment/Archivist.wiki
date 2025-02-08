In order to create a new module you will need to create the following:

Directory: module_name

File: name.txt

File: author.txt

File: index.php

File: functions.php (Optional)

File: installer_functions.php (Optional)

File: uninstaller_functions.php (Optional)

When accessing your module within Archivist you will navigate to yourdomain/?mod=module_name

If you need additional views (what we call actions) then you can create a file called action_name.php and access it by navigating to yourdomain/?mod=module_name&act=action_name. Whenever you need to specify an ID as a GET variable you can use $getid to retrieve the value of it (yourdomain/?mod=module_name&act=action_name&id=id_number)