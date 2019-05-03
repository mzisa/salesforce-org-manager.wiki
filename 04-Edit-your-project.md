To edit an existing project to add or remove metadata, run the tool and click on the OPEN PROJECT button.
Next select your workspace by the provided dropdown, select your project in the listbox located under the dropdown and click on the OPEN button:

![EditProject1](https://user-images.githubusercontent.com/49475604/56504183-0b04df80-6518-11e9-8e59-8897b9353f20.png)

> Tip: If you have only one workspace, it will automatically selected once you push the open project button, moreover if you have only one project for the given workspace it will be automatically selected too, therefore in this scenario you just need to click the OPEN button to access your project 🥇 

You will land to the main panel to edit your projects metadata, expand the node showing your login username to see the ORG content, then expand each specific node to see the context child metadata, for instance expand the ApexClass node to list the Apex classes published into your ORG.

Please notice that the metadata you already included in your project will be checked and highlighted in blue, the other metadata will not be checked and are listed in black color instead.

![EditProject2](https://user-images.githubusercontent.com/49475604/56504313-6931c280-6518-11e9-9453-20a30f337a5d.png)

> TIP: If you just created a new project none of the metadata are highlighted in blue color, of course

Now let's try to include some apex classes to your project, for instance AnimalLocator, AnimalLocatorMock. To do this check the mentioned classes and push the UPDATE PROJECT button

![EditProject3](https://user-images.githubusercontent.com/49475604/56504523-0856ba00-6519-11e9-8465-164ebe1a9960.png)

The metadata tree for the ORG will be reloaded and now if you expand the ApexClass node you will notice that the selected classes are now highlighted in blue meaning that they were added to your project successfully

![EditProject4](https://user-images.githubusercontent.com/49475604/56504533-17d60300-6519-11e9-9993-a12b9cf2d495.png)

Congratulations!!! You just added some items to your project from your ORG.

Beyond that edit your project adding metadata already existing in your ORG, Salesforce Org Manager let you create new metadata items inside your ORG and update your project at the same time: to explore the latter option let's see [how to create a new Apex class](hhttps://github.com/mzisa/salesforce-org-manager/wiki/05-Create-a-new-Apex-class)