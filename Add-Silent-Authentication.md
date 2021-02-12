# Silent Authentication changes

1. Add the script files  
   To the Scripts folder add the files:

   * [ms-adal-1.0.17.js](https://github.com/woo545/MVCSilentAuthForTeams/blob/main/MVCSilentAuthForTeams/Scripts/ms-adal-1.0.17.js)
   * [msteams.sdk-1.6.0.js](https://github.com/woo545/MVCSilentAuthForTeams/blob/main/MVCSilentAuthForTeams/Scripts/msteams-sdk-1.6.0.js)

     _(There may be a more recent version of these files, but they are untested at the time of this writing.)_

1. Make sure a current version of jquery exists in the **Scripts** folder. (currently 3.5.1 - Nuget should update this)

1. Create a Controller named _Auth_
   You can use the existing _AccountController _instead. The reason _Auth _is being used is to maintain consistency with the original sample code. To use _Account_, you'll have to replace any calls with _Auth_ to _Account_. 

Add Controller
Add Actions
Add Views

Where to source views?

Update Views (Why?)
Update Routing (Why?)
Update Account Sign on

Checklist
