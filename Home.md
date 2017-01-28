# Getting Started with Sitecore Ignition
## Developed by Jon Upchurch, George Chang, and Corey Smith of Perficient, Inc.
### What *IS* Ignition?
Ignition is a development accelerator and platform that combines good development practices in general and melds them with the concepts of Sitecore Helix in a way that is both easy to pick up and easy to use. We have built everything around the idea that anyone with a basic level of ASP.NET and C# capabilities should be able to start contributing to a project quickly from day 1 with as little setup, ramp-up time, and hassle as possible. Ignition is built around everything being extremely modular. Where Ignition 1.0 had a clear and linear dependency graph, Ignition 2.0 is designed to have almost NO dependency graph! Everything can live in isolation from everything else, from Features to Foundational elements to the core Website projects. We've spent a lot of time and effort to craft this to be the best we could make it and we're very proud of the result. We hope you like it as well!

### Components:
* Ignition.Foundation.Core: The core components of the framework that provide the interfaces and base classes for the whole system.
* Ignition.Foundation.CompositionRoot: To be added to a single web project, this provides the initial configuration of our IoC container as well as creating the foundation for all the rest of the modules to be independent but still work seamlessly together.

*Suggestion:* Install the Visual Studio project template from here: <https://github.com/sitecoreignition/Ignition.Foundation/blob/master/Ignition.Template.Project.zip>

### Getting Started
1. Install a clean version of Sitecore
2. Complete any initial setup of Sitecore including installing Sitecore PowerShell Extensions and any other packages you might use.
3. Install the Ignition starter package found here: <Link to come>
4. Create a new Ignition Project using the template above.
5. Update all Nuget packages as needed.
6. Either add references to Sitecore.Kernel and Sitecore.Mvc to your solution, or jump to the optional steps below.
7. Configure deployment and item serialization using your favorite tools! We recommend using Unicorn for serialization, and there are some sample configuration files included.
*Optional Steps*
8. Using either the windows command prompt or a tool such as Link Shell Extensions, create a symbolic link that points to your solution root directory. Name it "Solution" and it should be located in your Site folders at the same level as your data and website folders.
9. Create a _Publish, _Source folder in your solution root
10. Copy the contents of your Sitecore website folder into _Source. This will give you a clean point where you can clear out your website folder and recopy from the _Source folder for a refresh. Also, you can then reference all Sitecore dll's directly in there from your projects (See step 6 above).
11. Create a symbolic link called "Website" in the same folder as _Source. This should point to your Website folder in your deployed site.
