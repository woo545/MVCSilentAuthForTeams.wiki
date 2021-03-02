## Steps

1. Add the script files  
   To the Scripts folder add the files:

   * [ms-adal-1.0.17.js](https://github.com/woo545/MVCSilentAuthForTeams/blob/main/MVCSilentAuthForTeams/Scripts/ms-adal-1.0.17.js)
   * [msteams.sdk-1.6.0.js](https://github.com/woo545/MVCSilentAuthForTeams/blob/main/MVCSilentAuthForTeams/Scripts/msteams-sdk-1.6.0.js)

     _(There may be a more recent version of these files, but they are untested at the time of this writing.)_

1. Make sure a current version of jquery exists in the **Scripts** folder. (currently 3.5.1 - Nuget should update this)

1. Create a Controller named _Auth_  
   _Auth_ is used in order to maintain consistency with the original sample code. However, you can just as easily use the existing _Account_ Controller; you'll have to replace any calls for _Auth_ to _Account_. 


Add Actions  

`using System.Configuration;

 `public ActionResult msteamsSilent()`
        `{`
            `LoadViewBags();`
            `return PartialView();`
        `}`

        `// GET: Auth`
        `public ActionResult msteamsSilentStart()`
        `{`
            `LoadViewBags();`
            `return PartialView();`
        `}`
        `public ActionResult msteamsSilentEnd()`
        `{`
            `LoadViewBags();`
            `return PartialView();`
        `}`

        `private void LoadViewBags()`
        `{`
            `ViewBag.ClientId = ConfigurationManager.AppSettings["ida:ClientId"];`
        `}`


Add Views
msteamsSilent
msteamsSilentEnd
msteamsSilentStart

Where to source views?

Update Views (Why?)
Update Routing (Why?)
Update Account Sign on

Update WebConfig
    <add key="ida:ClientId" value="«AzureAppId»"/>

Checklist
