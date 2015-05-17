The core JRTrace functionality can be used from your own application. This includes finding JVMs, connecting to the target process, installing JRTrace classes into the target process and communication with the target process.

To see a minimal example application just install the SDK and use the "Plugins" view to import the "de.schenk.jrtrace.example" plugin into your workspace. This example application will open a small window that allows to connect to any running Java process on the same computer and to capture a stack trace from it. The supplied launch configuration `JRTrace Example Application.launch` can be used to launch it. This minimal application requires 22 plugins. Therefore also small footprint applications can be created.

The main API is the `IJRTrace` interface which can be obtained easily given the process id:

    IJRTraceVM jvm = JRTraceControllerService.getInstance().getMachine(pid, null);

Refer to the `IJRTrace` javadoc for details.