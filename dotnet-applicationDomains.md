
# Programming with Application Domains and Assemblies

Hosts such as ASP.NET and the Windows shell load the common language runtime into a process, create an application domain in that process, and then load and execute user code in that application domain when running a .NET Framework application. In most cases, you do not have to worry about creating application domains and loading assemblies into them because the runtime host performs those tasks.

However, if you're creating an application that will host the common language runtime, creating tools or code you want to unload programmatically, or creating pluggable components that can be unloaded and reloaded on the fly, you will be creating your own application domains. Even if you are not creating a runtime host, this section provides important information on how to work with application domains and assemblies loaded in these application domains.


# In This Section 

- **Application Domains**: Provides a conceptual overview of application domains
- **Using Application Domains**: Provides examples of creating, configuring, and using application domains
- **Assemblies in .NET**: Provides a conceptual overview of assemblies
- **Programming with Assemblies**: Describes how to create, sign, and set attributes on assemblies

  
## Application Domains

Operating systems and runtime environments typically provide some form of **isolation** between applications. For example, Windows uses **processes** to isolate applications. 

Application domains provide an isolation boundary for **security**, **reliability**, and **versioning**, and for **unloading assemblies**.


### The benefits of isolating applications

**Process:** Historically, process boundaries have been used to isolate applications running on the same computer. Each application is loaded into a separate process, which isolates the application from other applications running on the same computer.

**Isolation:** The applications are isolated because memory addresses are process-relative; a memory pointer passed from one process to another cannot be used in any meaningful way in the target process. In addition, you cannot make direct calls between two processes. Instead, you must use proxies, which provide a level of indirection.

**Type-safe:** Managed code must be passed through a verification process before it can be run (unless the administrator has granted permission to skip the verification). The verification process determines whether the code can attempt to access invalid memory addresses or perform some other action that could cause the process in which it is running to fail to operate properly. Code that passes the verification test is said to be type-safe.

**TIP -** Type-safe code provide as great a level of isolation as the process boundry, at a much lower performance cost.


**Server scalability:** You can run several application domains in a single process with the same level of isolation that would exist in separate processes, but without incurring the additional overhead of making cross-process calls or switching between processes. The ability to run multiple applications within a single process dramatically increases server scalability.

**Security:** Isolating applications is also important for application security. For example, you can run controls from several Web applications in a single browser process in such a way that the controls cannot access each other's **data** and **resources**.

The isolation provided by application domains has the following benefits:

- **Faults** in one application cannot affect other applications. Because type-safe code cannot cause memory faults, using application domains ensures that code running in one domain cannot affect other applications in the process.

- Individual applications can be **stopped** without stopping the entire process. Using application domains enables you to **unload** the code running in a single application.

- Code running in one application cannot directly access code or resources from another application. The common language runtime enforces this isolation by preventing direct calls between objects in different application domains. Objects that pass between domains are either copied or accessed by proxy. If the object is copied, the call to the object is local. That is, both the caller and the object being referenced are in the same application domain. If the object is accessed through a proxy, the call to the object is remote.

- **The behavior of code** is scoped by the application in which it runs. In other words, the application domain provides configuration settings such as application version policies, the location of any remote assemblies it accesses, and information about where to locate assemblies that are loaded into the domain.

- Permissions granted to code can be controlled by the application domain in which the code is running.

**TIP -** You cannot unload individual assemblies or types. Only a complete domain can be unloaded.












 




