Modules are the way dynamic content is created with Twister. In essence, they are jarfiles that have access to the Twister API. On startup, Twister looks for modules in its ```modules/``` directory, and loads any that it finds. The Twister API allows modules to handle requests and modify normally static content before it gets sent to the browser, as well as configure the server while running. This allows your module to do useful things such as reload modules, shutdown the server, reload configurations, and modify responses before they get sent.

# Good module practices
A good module is **portable**. A module should be able to work on any Twister instance, and be independent from platform-specific applications and files.

A good module is **configurable**. Modules should work for the user, not the other way around. A module that can be configured to meet a user's needs is a useful module.

A good module is **flexible**. A module that is tolerant of faults and unusual environments will work smoothly and consistently, while a module that fails when an exception is thrown is useless.

# Making a new module
To begin creating a module, create a new Java project. In the build path, be sure to include the latest [release](https://github.com/TermerMC/Twister/releases) of Twister. In any package, create a new class called ```Module``` implementing [TwisterModule](https://termer.net/javadocs/twister/0.2/net/termer/twister/module/TwisterModule.html). This will be the class recognized by Twister on startup.

[< Configuring redirects](https://github.com/TermerMC/Twister/wiki/Configuring-redirects)   |   [The Module class >](https://github.com/TermerMC/Twister/wiki/The-Module-class)