# Introduction
Creating Python apps is actually a simple process, with DesktopAI, PIP already comes preinstalled, as well as support libraries from DesktopAI. To get DesktopAI to speak directly with Python, I've developed a series of classes to handle dependency injection, paths and also create Python as a child process. 

This simply works like this -> desktopai -> python -> console -> desktopai

This put even more simply means: DesktopAI's Launch script for your app, creates a PythonUIApp instance, from which you launch your python script, this then awaits a **JSON** response from the console. When this response is given, it updates the affected nodes in Electron BrowserWindow. The browser will also send events back to python, these can be click, keydown, keyup, focus, blur, input and change, more will be coming but in the meantime, these are the basic allowed events (These aren't ready yet). 

## Directory Structure
![image](https://user-images.githubusercontent.com/106264566/172490445-6f5749c4-44b8-4f27-8c50-e5af60c77efa.png)

inside the "apps/ext" folder, is where app folders reside. I wouldn't recommend holding any personal details on the local machine, as this system is open source, eventually I will be adding in support for permissions by apps, but for the mean time, its open field. Any sensitive information you don't want other scripts seeing, Store the data externally.

## Step 1
### Creating MyApp

inside the "apps/ext" folder, create your apps folder name, I'd personally recommend "com.mycompany.myapp" sort of structure, to avoid conflicts with other apps. Go ahead and open that folder.

### manifest.json
`{
	"module": {
		"vendor": "YourName@YourCompany" , 
		"version": "1.0.0" , 
		"permissions": [
			//leave blank for now, this will be used further down the line
		]
	} , 
	"meta": {
		"name": "MyAppName" , 
		"icon": "icon.png" , //same folder as manifest.json
		"description": "My First DesktopAI Application"
	} , 
	"events": {
		//learn about these further along
	} , 
	"drawer": { //visible to the app launcher
		"visible": true
	} , 
	"launch": "scripts/launch" // your launch script
}`

### scripts/launch.js (Loaded by require)

![image](https://user-images.githubusercontent.com/106264566/172491413-7684ba6c-a72a-4aed-8116-7bbb2add136f.png)

This is how your scripts/launch.js file should look, however, swap out init.py for whatever script you want.

### layouts/app.json
This, can be used rather than creating block upon block in Python, there's a couple of tricks to the layouts too.
`{ "Component": "View" , "id": "my-app" , "css": "position:absolute;top:0px;left:0px;right:0px;bottom:0px;" , "attributes": {} , "children": []}`
So, what's happening? First, "Component", this references the View, if no dot is found in the string, it loads the component from the View Module, otherwise, it will load a custom defined view. 
"**id**" is a unique value, in order for events to work correctly, you need to specify an ID, otherwise, you will
never be able to listen to events. 
"**css**" since the Component Library converts json to html, you can specify the css string of the components node.
"**attributes**" this is a object, the attribute name being the object key, and the value being the object value.
{ "class": "button button-active" } => class="button button-active"
"**children**" when creating dynamic and big components, using children can save you time rather than creating objects in your python file and creating line upon line of code. 

### app.png
This goes in the root folder of your app, its the apps icon for the launcher. 


This is how you create an app in Python for DesktopAI