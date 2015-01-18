JRTrace default is to put all injected code into the bootclasspath. This works fine for most/many cases. This example prints the current stack and inspects the first argument of the Eclipse 'IResourceChangeListeners'. The first argument of the listeners is injected into the first par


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

However this restricts the injected code to the classes that are on the bootclasspath and sometimes it is useful or required to use classes of the target system.

In JRTrace this can be achieved by using the 'classloaderpolicy' attribute on the 'XClass' annotation:

    @XClass (classes="org.eclipse.core.resources.IResourceChangeListener",derived=true,classloaderpolicy=XClassLoaderPolicy.TARGET)
    public class SampleHelperLib extends HelperLib
    {
    	@XMethod(names="resourceChanged")
    	public void showHelp(@XParam(n=1) IResourceChangeEvent e)
    	{		
    		traceStack(3);
    		if((e.findMarkerDeltas(IMarker.PROBLEM, true).length>0)) System.out.println("A marker delta...");
    	}
    }



    