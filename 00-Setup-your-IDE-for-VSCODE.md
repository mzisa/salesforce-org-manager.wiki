## Initial Setup

* Install the following JRE : [jre-8u212-windows-i586.exe](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
* Install VISUAL STUDIO CODE: [Download for Windows - User Installer 32bit](https://code.visualstudio.com/Download)
* Install SALESFORCE CLI: [Download for Windows x86](https://developer.salesforce.com/tools/sfdxcli)
* Run Visual Studio Code
* In VSCODE install the **Salesforce Extension Pack**, just sit tight until all the dependencies are installed...
* Download **SALESFORCE ORG MANAGER** from GITHUB. You just to keep only the "\SalesforceOrgManager\SalesforceOrgManager\bin\Debug" folder
* Run **SalesforceOrgManager.exe**
* Setup your first Salesforce project as explained in SALESFORCE ORG MANAGER documentation:

        https://github.com/mzisa/salesforce-org-manager/wiki/01-Getting-started
        https://github.com/mzisa/salesforce-org-manager/wiki/02-Initial-settings
        https://github.com/mzisa/salesforce-org-manager/wiki/03-Create-a-new-project

* If you want also to import any existing metadata, classes, etc. from your org, just follows the steps reported here

## Work with your brand new Salesforce project by Visual Studio Code
* Run VSCODE
* Select the menu option: File --> Open Folder and select the folder where your Salesforce code project was created
* Using the key shortcut **[CTRL] + [SHIFT] + [P]** open VSCODE command bar
* Write down "sfdx" and then select the option **SFDX: Authorize a Dev Hub**
* Login to the target org by the browser, you can close the browser once logged in
* Delete .eslintrc.json, jsconfig.json files from the folder lwc in your VSCODE project as they might cause malfunctions during deploy activity
* Work as usual by editing your class files, triggers, lightning components etc., your changes will be saved on your local filesystem and not commited to the target org
* Once you are ready to commit your changes to the target org, select the menu option: View --> Terminal
* Put the following command: `sfdx force:mdapi:deploy -d force-app/main/default/ -u "[yourOrgUserName]" --wait 1`
* Replace the placeholder **[yourOrgUserName]** with the username for the working org and hit enter
* Salesforce will compile your all your source code and deploy it to the target org committing your changes