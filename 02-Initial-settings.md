This is the Settings form:

![initialsettings](https://user-images.githubusercontent.com/38408141/53798651-facd7c80-3f38-11e9-97ed-280bd36afa51.png)

> Wow, a lot of stuff here! However you need just to set a few things to be done...

First provide a path on your filesystem which will be your current workspace that host your code projects, you need to put a directory path, for instance: *c:\mycode\myWorskpace*

![initialSettings2](https://user-images.githubusercontent.com/49475604/56502113-844d0400-6511-11e9-927a-de9cf37b9031.png)

> Warning: the provided directory must already exist on your filesystem, so create it before you indicate it as a workspace

Once done click on ADD NEW WORKSPACE button, your workspace will be listed into the WORKSPACE LIST panel.
> In most cases you would need just only one workspace, but of course you can have any, depending on your purpose.

Leave the DEFAULT METADATA FOR NEW PROJECT section as is for the moment and move to the KEYSTORE CONFIGURATION.
Click on CREATE NEW LOGIN GROUP button under LOGIN GROUP MANAGEMENT, then provide the name for the new login group in the textbox below, for instance **MyLoginGroup**, and click on the SAVE button.

![initialSettings3](https://user-images.githubusercontent.com/49475604/56502215-e0b02380-6511-11e9-8c7c-1411f96790a0.png)

Now select the added login group by the SELECT LOGIN GROUP dropdown and click on the MANAGE LOGINS button:

![initialSettings4](https://user-images.githubusercontent.com/49475604/56502495-c88cd400-6512-11e9-8113-8daaf680588d.png)

The LOGIN MANAGEMENT area will be activated, in this area click on the CREATE NEW LOGIN button and provide the information to connect to the target Salesforce org, then mark the USE AS DEFAULT option, use the SANDBOX check option to set if the account belongs to a Sandbox org (checked) or to a Developer/Production oeg (unchecked) and click on the SAVE BUTTON.

![initialSettings5](https://user-images.githubusercontent.com/49475604/56502593-21f50300-6513-11e9-98fe-85e69d998e37.png)

Once done close the settings form and see how to [Create a new project](https://github.com/mzisa/salesforce-org-manager/wiki/03-Create-a-new-project).
