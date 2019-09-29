## Step 1
When you open DBClient, Connection Chooser will automatically pop up. Click on the **New** button to add new connection configuration properties. We will create a new one for the javadb (Derby) in embedded Mode.
![cnx_chooser.png](images/tutorials/startup_javadb_embedded/cnx_chooser.png)
## Step 2
In the Connection Properties dialog, enter a new name for the Connection, In this tutorial, we will choose (any-name) for the connection name.
You can also use a **Group** Name. In this tutorial, we will choose (Tutorial) for the connection group.
For the Driver, we choose (Derby/Embedded) from the provided Combobox. The checkbox next to the Driver may be used to show ALL Supported Driver even though driver files are not installed.
Then for the URL, click on the **Edit By Field** button (it's the button "..." next to the URL label).

+ **Name** is just a label to be used in DBClient. It does not depend on database schema for instance.
    - **Group** name is used to organize your connection configurations. When you use __SwingLabs Library Addons Plugin__ (it is installed by default) your connections will be grouped in the tree according to this parameter.
+ **Group** name may contain slash (**/**) character. In that case, it defines Tree Path in your organization.
+ **Driver** Combobox proposes all supported (defined in the Driver Manager). 
    The checkbox next to the Driver may be used to show **ALL** Supported Drivers even though driver files are not installed.
+ **Url** is the JDBC URL needed for connection to your database. 
    you can use different variables in the url. just right-click to show a popup that lets you include these variables.
    For instance you can use the user home folder variable in the following form
    <pre>jdbc:derby:<b>${user.home}</b>/dbclient-test/db/mydbname;create=true</pre>
    If a valid extension (Plugin) is installed for your database type you can use the **Edit By field** functionnality (the "..." button).

![cnx_editor.png](images/tutorials/startup_javadb_embedded/cnx_editor.png)

## Step 3
Here enter the folder for your embedded javadb Database. Use a non existant folder. In the tutorial I used "/home/vpc/Desktop/test/dbclient/db/mydbname". In windows plateform you can use "c:\db\mydbname" for example.
![cnx_db_editor.png](images/tutorials/startup_javadb_embedded/cnx_db_editor.png)
![cnx_db_path.png](images/tutorials/startup_javadb_embedded/cnx_db_path.png)
![cnx_db_editor2.png](images/tutorials/startup_javadb_embedded/cnx_db_editor2.png)

## Step 4
Now you can enter your login and password. The password is encrypted in the configuration files so don't worry about security issues. 
But if you still prefer not to save it do check the **Ask me on connect** checkbox next to the password.
The **Auto connect** checkbox enables the opening of the main panel on dbclient startup.
Finally, click on the Ok button to validate and return to the Connection chooser.
![cnx_editor2.png](images/tutorials/startup_javadb_embedded/cnx_editor2.png)

## Step 5
Now choose the connection you want to use and then click on the Connect button.
![cnx_chooser2.png](images/tutorials/startup_javadb_embedded/cnx_chooser2.png)

## Step 6
Use the Main Panel (SQL Tab) to write SQL and click on the Execute button.
![main_sql.png](images/tutorials/startup_javadb_embedded/main_sql.png)
On Database Objects **Explorer** (Left Panel) you can use the contextual menu (right-click) to perform standard operations like listing the content of a Table.
![main_main.png](images/tutorials/startup_javadb_embedded/main_main.png)

