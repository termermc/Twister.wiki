If you have followed the instructions on the previous page, you should have a class called ```Module``` that looks like this:

```
public class Module implements TwisterModule {
	
	@Override
	public void initializeModule(Twister instance) {
		
	}
	
	@Override
	public String moduleName() {
		return null;
	}
	
	@Override
	public int modulePriority() {
		return 0;
	}
	
	@Override
	public void shutdownModule() {
		
	}
	
	@Override
	public double twiserVersion() {
		return 0;
	}
}
```
If you were to compile this now, your module would be called ```null``` and wouldn't do anything. Let's change that!

## The ```initializeModule``` method
This method is called when the module has been loaded, and is ready to be run. ```instance``` provides the current instance of Twister. This is where you should setup everything.

## The ```moduleName``` method
This method is executed when the module is loaded to get its name. To make this work, simply return a String with the name of your module.

## The ```modulePriority``` method
This method is executed when the module is loaded and is being sorted. Return a value from [ModulePriority](https://termer.net/javadocs/twister/0.2/net/termer/twister/module/ModulePriority.html), such as LOW, MEDIUM, or HIGH.

**LOW** means the module will be loaded last, and shutdown first.

**HIGH** means the module will be loaded first, and shutdown last.

**MEDIUM** means the module will be loaded ans shutdown in between **HIGH** and **LOW**

## The ```shutdownModule``` method
This method is executed when the module is being shutdown. All shutdown, file saving, and unregistering of handlers should be done here.

## The ```twisterVersion``` method
This method is executed when the module is loaded, and is used to determine if the module is incompatible with the current running version of Twister. This method should return the version of Twister this module was made for, i.e. ```0.2```.

[< Developing modules](https://github.com/TermerMC/Twister/wiki/Developing-modules)   |   [RequestHandlers >](https://github.com/TermerMC/Twister/wiki/RequestHandlers)