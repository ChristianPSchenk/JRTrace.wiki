Once you have installed the JRTrace feature have a look at the help system. It contains a short step-by-step tutorial to run a simple example.

The short story is:
* create a new JRTrace Project. Just keep the sample settings. The default example that is generated will instrument all IResourceChangeListeners to print a short message.
* create a new JRTrace Launch configuration.
* Run the launch configuration to connect to your target application (for the default example the target application should be an Eclipse RCP application).
* Check the JRTrace Console: all output from your application will be redirected to the console. If you add a new file now in your target RCP, you should see the IResourceChangeListeners print a short message.

Launch Configuration Dialog:


![Launch Configuration](https://raw.githubusercontent.com/ChristianPSchenk/JRTrace/master/de.schenk.jrtrace.help/html/pics/launch1.png)

Example Screenshot of an active tracing Session:

![Active Session](https://raw.githubusercontent.com/ChristianPSchenk/JRTrace/master/de.schenk.jrtrace.help/html/pics/activeSession.png)
