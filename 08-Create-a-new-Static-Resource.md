To create a new Static Resource, run the tool and click on the OPEN PROJECT button.
Next select your workspace by the provided dropdown, select your project in the listbox located under the dropdown and click on the OPEN button:

![EditProject1](https://user-images.githubusercontent.com/49475604/56504183-0b04df80-6518-11e9-8e59-8897b9353f20.png)

You will land to the main panel to edit your projects metadata. Here click on the NEW STATIC RESOURCE button:

![CreateNewStaticResource1](https://user-images.githubusercontent.com/49475604/56506484-e6603600-651e-11e9-8770-9deb28e94db2.png)

The New Static Resource form appears:

![CreateNewStaticResource2](https://user-images.githubusercontent.com/38408141/54120819-04ebf100-43f9-11e9-94f4-6795bffb2aa8.png)

Provide the requested information and then click on the CREATE button (or click on the CANCEL button if you want to cancel this operation): if the static resource is a single file, select the SINGLE FILE, instead if the static resource is a zipped file, select ZIPPED RESOURCE BUNDLE option. Regarding the **single file** option, the tool will create the new resource with a sample text file, then you will have to replace the static resource content on your own. Regarding the **zipped resource bundle** case, instead, the tool will create the new resource with a sample zip file, then you will have to replace the static resource content, in this scenario the zip file, on your own.

The metadata tree for the ORG will be reloaded and now if you expand the StaticResource node you will notice that the new trigger is now highlighted in blue, meaning that it is included in your project now, as expected!

![CreateNewStaticResource4](https://user-images.githubusercontent.com/49475604/56506659-7e5e1f80-651f-11e9-9894-8ff6445a30b7.png)

Yet, if you go through your filesystem and open the staticresources folder inside your project you will find the new static resource you added right now:

![CreateNewStaticResource5](https://user-images.githubusercontent.com/49475604/56506727-a6e61980-651f-11e9-9f60-3291f5eb5d82.png)