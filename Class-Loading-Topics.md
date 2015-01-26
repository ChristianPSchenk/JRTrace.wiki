JRTrace default is to put all injected code into the bootclasspath. This works fine for most/many cases. This example prints the current stack and inspects the first argument of the Eclipse 'IResourceChangeListeners'. The first argument of the listeners is injected into the first parameter as 'Object':


    @XClass (classes="org.eclipse.core.resources.IResourceChangeListener",derived=true)
    public class SampleHelperLib extends HelperLib
    {
    	@XMethod(names="resourceChanged")
    	public void showHelp(@XParam(n=1) Object e)
    	{		
    		traceStack(3);
    		inspect(e,3);
    	}
    }

However this restricts the injected code to the classes that are on the bootclasspath and sometimes it is useful or required to use classes of the target system. For example it can be quite an effort to determine if this 'IResourceChangeEvent' represents a non-empty Problemmarker change event if you cannot use the Eclipse APIs.

In JRTrace other classloaders can be used by specifying the 'classloaderpolicy' attribute on the 'XClass' annotation:

    @XClass (classes="org.eclipse.core.resources.IResourceChangeListener",derived=true,
                            classloaderpolicy=XClassLoaderPolicy.TARGET)
    public class SampleHelperLib extends HelperLib
    {
    	@XMethod(names="resourceChanged")
    	public void showHelp(@XParam(n=1) IResourceChangeEvent e)
    	{		
    		traceStack(3);
    		if((e.findMarkerDeltas(IMarker.PROBLEM, true).length>0)) System.out.println("A marker delta...");
    	}
    }

In this example the injected code uses the policy 'TARGET'. Basically that means, that the injected code will have access to the same classes as the class into which it was injected. To compile such a class of course you need to make all those classes available to your JRTrace project as well. You can do that easily by converting the JRTrace project into a plugin project and adding the 'org.eclipse.core.resources' plugin to your dependencies.

These possibilities gives the developer a lot of options but he has to be aware of how this is done internally. Actually JRTrace will create one `Class<?>` and one instance object using the required classloader for every location where the code will be injected. In the above example for the `TARGET` policy, a lot of different classloaders might be required since probably most listeners are in different plugins and therefore have different classloaders. So actually there are as many different JRTrace Java classes as classloaders in the target system. If you are using static fields to collect data, there will be one static field per classloader. 

So assume you want to collect the names of all `IResourceChangeListeners` in an `ArrayList`: It is not possible to just put a static field in the above code. In this case the easiest solution would be to name the `NAMED` classloaderpolicy:

    @XClass (classes="org.eclipse.core.resources.IResourceChangeListener",derived=true,
    classloaderpolicy=XClassLoaderPolicy.NAMED,classloadername="org.eclipse.core.resources.ResourcesPlugin") 

JRTrace will now try to find the class specified in `classloadername` and use its classloader for the injected code. Therefore it is ensured that there is exactly one JRTrace Java class for this code and static fields may be used.

Another approach to solve the same problem is to use a helper class like this:
    
    @XClass(classloaderpolicy=XClassLoaderPolicy.BOOT)
    public class ResourceChangeListenerCollector {
    	static List<String> list=new ArrayList<String>();
    	public static void add(String name) {
    		list.add(name);		
    	}
    }

This is basically a plain class that is not intended for injection but for use by other injected classes. But why is the `classloaderpolicy` attribute required? All classes without the `@XClass` annotation will be loaded by the same classloader as the classes that use it. Since this class is intended to be used by the above `SampleHelperLib` with `TARGET` policy, again we would end up with a lot of different Java classes, one for each classloader.  

Specifiying `BOOT` as classloaderpolicy effectively tells JRTrace to use the boot classloader for this class and we will end up with one `Class<?>` only.

Bottom Line: the classloaderpolicy adds a lot of possilities. But be careful! You can imagine that it is easy to end up with `NoClassDefFound` or similar exceptions. JRTrace doesn't validate up-front if the chosen classloaderpolicy makes sense and it cannot validate up-front if all the classes that were there at compile time are really available in the target system at runtime.


   