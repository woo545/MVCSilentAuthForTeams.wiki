# Silent Authentication in MVC (.NET Framework) for Microsoft Teams

Creating an MVC app that can be used as a Teams App requires a different sort of login from what Microsoft's built-in template (VS 2019) provides you. This is called "Silent Authentication" which is documented everywhere when you know what to look for. However, implementing the silent login via MVC took some extra steps. 

1. [Create a new MVC Project](https://github.com/woo545/MVCTeamsSilentAuth/wiki/Create-a-new-MVC-Project-(.NET-Framework))
1. Update NuGet Packages
1. Update MVC Project to use Silent Authentication
1. Configure Azure
1. Create and install Teams Manifest.

https://github.com/blowdart/AspNetSameSiteSamples/blob/master/AspNet472CSharpMVC5/SameSiteCookieManager.cs