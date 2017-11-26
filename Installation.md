**Installation Notes:** Using MySQL, create the *viz* database and associated credentials.  Next, run *install_viz.sql* found in the *install* directory.  Copy the extracted download contents to your web server root folder.  Make sure to include your connection information and credentials in the *config.php* file.

The default admin credentials are as follows:

     username: admin
     password: admin

The default editor credentials are as follows(no user admin access):

     username: edit
     password: edit

The default view-only credentials are as follows(no edit or user admin access):

     username: demo
     password: demo

![UserAdmin Image](https://owlhousellc.com/oh_viz_useradmin.png)

**Sample Data Installation Notes(Optional):** For examples/sample data, create a database named *sampledb* and run the *sampledb.sql*. Next, run the *sample_tabs.sql* and *sample_visualizations.sql* on the *viz* database. The visualizations will need to be updated with the correct connection/authentication information by clicking on the cog icon, going in to Manage Visualizations, and editing each.

Once the installation is complete, the *install* directory should be deleted.