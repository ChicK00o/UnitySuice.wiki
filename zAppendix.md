
**********************************************************************************
Discussion with Joseph Cooper :

- Execute Order has to be manually called in some service. One service injects all singleton and it calls an init function manually. Thats how Google does it at least based on guice example
    + will think on writing execution priority in attribute for unity updates and initialization of modules
- Injecting into mono behaviors is not what suice was made for, mono behaviors are to be controlled by services or controller. They should have one responsibility, managing the 2d/3d view and creating an api to manage it. 
- U should have a class instantiate mono behaviors via suice manager class and management class. mono behavior can be created via factories and then manually injected but i didn't create that functionality because it is inefficient to use reflection during runtime. all should be injected using reflection only at startup.
- For caching of reflection data, all mono behavior to be injected would have to instantiated at startup.
    + if thats like a list for leader-boards or ton of characters on a screen, it will take several seconds to start the game
- Good alternative : 
    + have a service or controller spawn your mono behavior and add hook events to call other services and do logic 
    + that service will be responsible for the life-cycle of that mono behavior type
    + and the mono can strictly do world logic and fire events for the service to listen too
- In MVC the suice would be the c and the mono would be the v
- Clear code separation :
    + other reason why u have to do this way is that if you manually inject via parameter injection you cant unit test it
    + if you keep this clear separation you can write unit tests and mocks without any effort
- check out unity test tools as well
- http://www.javabeat.net/introduction-to-google-guice/ : *Read This*

**********************************************************************************

Additional Data:
- Other Dependency Injection Framework
    + [Zenject](https://github.com/modesttree/Zenject)
        * '+' ve Pre caching of Reflection - [Here](https://groups.google.com/forum/#!topic/zenject/Qp1362CY5Fs)
        * '+' ve conditional binding
        * '+' ve multiple bindings
        * '-' ve no technical extensions for events and commands
    + [Adic](https://github.com/intentor/adic/)
        * '+' ve basic DI/IOC framework
        * '+' ve Pre caching of data would happen if all binding are defined in the context, for multiple context a common reflection cache should be shared
        * '-' ve for monobehaviour injection Inject needs to be called in Start()
        * '-' ve IUpdatable does not work across scene changes
    + [StrangeIOC](https://github.com/strangeioc/strangeioc)
        * '+' ve Defined framework
        * '+' ve Ability to Pre cache reflection data
        * '+' ve creating binding from json
        * '-' ve Coupled with Unity3D dll, hence cant be used outside of unity, i.e. for server side implementation
    + [Inconspicuous.Framework](https://github.com/inconspicuous-creations/Inconspicuous.Framework)
- Ideas to Check
    + Inject in mono behavior using constructor :: http://forum.unity3d.com/threads/dependency-injection-monobehaviours-and-constructors.323587/
- Other libraries to check out
    + Reactive extensions for unity3D - UniRX and others