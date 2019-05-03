To create a new Apex class, run the tool and click on the OPEN PROJECT button.
Next select your workspace by the provided dropdown, select your project in the listbox located under the dropdown and click on the OPEN button:

![EditProject1](https://user-images.githubusercontent.com/49475604/56504183-0b04df80-6518-11e9-8e59-8897b9353f20.png)

You will land to the main panel to edit your projects metadata. Here click on the NEW APEX CLASS button:

![CreateNewClass1](https://user-images.githubusercontent.com/49475604/56504801-06412b00-651a-11e9-9e7a-771f4a051ae8.png)

The new Apex Class form appears:

![createnewclass2](https://user-images.githubusercontent.com/38408141/53878192-831c5200-400b-11e9-9a35-bdfed01e0a13.png)

Provide the requested information and then click on the CREATE button (or click on the CANCEL button if you want to cancel this operation).

The metadata tree for the ORG will be reloaded and now if you expand the ApexClass node you will notice that the new class is now highlighted in blue, meaning that it is included in your project now, as expected!

![CreateNewClass4](https://user-images.githubusercontent.com/49475604/56505060-cf1f4980-651a-11e9-8e84-b16b7b717acc.png)

Yet, if you go through your filesystem and open the classes folder inside your project you will find the new class you added right now:

![CreateNewClass5](https://user-images.githubusercontent.com/49475604/56505151-173e6c00-651b-11e9-87c3-87173fc9fd3e.png)

> TIP: Once you add a new class to your project, if you try to open it by a text editor you will notice that it is just a skeleton of your Apex class and you are required to provide its business logic. Remember that Salesforce Org Manager is a tool to edit the metadata of your project and so it is actually a tool that helps coding **but not a tool FOR coding**. If you want to know how Salesforce Org Manager can interact with Visual Studio Code for coding activities plese have a look to section...

Beyond that apex class creation you can also create apex triggers, apes pages, apex components and lightning related metadata too. To know how to build such metadata, please have a look to the related wiki pages.