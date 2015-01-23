In this tutorial, we build a simple web app, **Task Manager** with ReactJS and Parse, and finally package it as mobile app using PhoneGap. The purpose of this application is to create new task and add multiple notes to these particular task. The source code of the app is available from [here](https://github.com/AccelNA/react-parse).
###Table of Contents  
* [Introduction to MBaaS][]
* [Introduction to Parse][]
* [Introduction to ReactJS][]
* [Introduction to PhoneGap][]
* [Allow user to create new Task][]
* [Conclusion][]

##<a name="Basic-concept-of-MBaaS"></a>Introduction to MBaaS
### What is MBaaS? 
**_Mobile Backend As A Service_**(MBaaS) is also known as **_Backend As A service_**. MBaaS is basically cloud computing category and which should be easy for developer setup backend operations. Some essential backend operations are _cloud based data storage_, _user management_, _push notification_ and _file management_. All these backend operations consider as service and provides full abstract layer on all these features. MBaaS is not a new idea. It is gradually grow up from Infrastructure As A Service(**IaaS**), Platform As A Service(**PaaS**). Some other backend service like _analytics_, _locations_, _messaging_ and _crash reporting_ also consider as a service in MBaaS.
### Why MBaaS?
  Web and mobile app require some similar set of operations on the backend like push notification, data storage, file management and user management. When a developer is begin to developing an app should need to redevelop each of these operation one by one. Developer can avoid all these repeat operation by MBaaS.
Then also app development team need to  
* Reduce the development cost.
* Reduce the development time. 
* Reduce maintenance cost.
* Reduce Time To Market(TTM).
* Improve quality.
* Handle security.
* Handle app growth.<br>

**MBaaS assure lot of business benefits.<br>**
1. Backend infrastructure and integration layer are pre-build. So developer can quickly build their app.<br>
2. Due to cloud storage MBaaS provides high Scalability.<br>
3. Better app with performance.<br>
4. More margin and Profit.<b>
### How MBaaS?
There is no single provider meet all of you requirement but some common features are available most of MBaaS provider. We have lot of MBaas providers available in market like <a name='parse'></a>_**Parse**_, _**Kinvey**_, _**Cloud Mine**_ and _**BAASBox**_ etc. MBaaS Providers providing SDKs and APIs that work for app development on multiple platform. 

##<a name="Basic-concept-of-Parse"></a>Introduction to Parse<br>
Parse is the one of the MBaaS provider, Which was launched in 2011. Parse is a platform for developer build on Amazon Web Services(AWS).   
### What is Parse?
Parse is MBaaS provider, Which allow mobile app developer to forget server maintenance, Push notification, Analytics, Data storage and social integration. Parse offers MBaaS for Android, IOS, Windows phone and Web application. Different functionality offer by Parse are:
* Data storage/File Storage
* Push notification
* User management
* Geo location support
* Social integration(Facebook and Twitter). <br>

### How Parse?
Parse provide rich set of SDKs and well written document available. Developer can easy to download and integrate with application. First, You need to register on free or paid plane (https://www.parse.com) based on your needs. Download and install Parse provided SDKs. In this tutorial will guide you through todo application based on Javascript SDK. You will note that the entire application is simple static file. This is the beauty of Parse application. No need to bother about backend services.  

### Why Parse?
Parse is the most popular MBaaS vendor than all other service providers. Parse Development makes creation of mobile apps easier because the developer is not hampered by concerns about complicated infrastructure and server maintenance. If you want to your data accessible outside of single device then you can use parse as backend service. Parse also  assure your push notification operation easily.

####The main benefits of using parse is:
* It’s easy to use, quick to set up, and is scalable.
* It saved us on development time as well as costs.
* The Parse system is a super-convenient and easy way to fuel our mobile apps and avoid data and social networks management hassles.

##<a name="Basic-concept-of-React-JS"></a>Introduction to ReactJS<br>
ReactJS is a JavaScript library for building user interface, which is developed by Facebook.   
### What is ReactJS?
React is a UI library developed by Facebook to create interactive & reusable UI components. It uses a concept called Virtual DOM, which renders specific nodes based upon state change.  This takes least amount of time for DOM manipulation. The key point is we can run react js not only on client side but also on server side.

### How ReactJS works?
React JS works based on its virtual DOM concept and its basic building blocks are called components. The recommended way to write React apps is by using a language called JSX.
#### Components
A component is the smallest possible part of a group of DOM. We can break down our application into smaller components like header, menu, title, form, listing, footer etc. This helps to keep easily maintainable and reusable. We can use the _**createClass**_ method to create custom component classes.  After that we can render it to our document using the _**render**_ method. 
#### Virtual DOM
The virtual DOM concept is an internal implementation, which makes out it’s amazing rendering performance. When something changes, the suitable object in the tree is marked as dirty. Then when React is finished handling events, all dirty objects and their children get recreated.  It then finds the differences between the new tree and the old one using React’s diff algorithm, and updates the DOM.
#### JSX
JSX allows you to initialize React components by using an HTML-like syntax directly in your code. It is converted into JavaScript before being interpreted by the browser. JSX is completely optional ,we can also use regular JavaScript. We include /** @jsx React.DOM */ pragma at the beginning of your file! This tells JSX to process the file for React.
#### PROPS
We can use attributes in components is called props, short for properties. These are available in our component as _this.props_. They are passed from the parent and are owned by the parent. These are immutable.
#### State
To implement interactions, we have a state to the component . State is set using the _setState_ method, triggers UI updates.
#### Component Specifications
##### render
The render method analyze _this.props_ and _this.state_ and return a single child component.
##### getInitialState
This executes once during the lifecycle of the component and sets up the initial state of the component.
##### getDefaultProps
To get the default props if the parent hasn't passed it. This invoked once and cached when the class is created.
#### Lifecycle Methods
* componentWillMount – Invoked once, on both client & server before rendering occurs.
* componentDidMount – Invoked once, only on the client, after rendering occurs.
* shouldComponentUpdate – Return value determines whether component should update.
* componentWillUnmount – Invoked before unmounting a component.

### Why ReactJS?
Accessing the DOM is still the slowest part of a modern web application; here is the significance of ReactJS. Its virtual DOM concept powers amazing rendering performance. It offers you the ability to create your own components, it keep maintainability and reusability. We can use React JS along with other JS frameworks such as angular, backbone and jQuery. We can run react js both on client side and on server side.

#### Who Uses React.js?
* Instagram.com  
* Facebook.com
* Khan Academy  
* Sberbank
* The New York Times’ 2014 Red Carpet Project 

##<a name="Introduction-to-PhoneGap"></a>Introduction to PhoneGap
#### What is PhoneGap?
PhoneGap is mobile development framework introduced by Nitobi. PhoneGap is purchased by Adobe in 2011.  It is open source framework that allow user to build mobile app using standard HTML, CSS and Javascript. PhoneGap development  tool bundle Javascript, HTML and CSS files into platform specific deployment packages. 

##### PhoneGap supports a wide variety of platforms:
* iOS
* Android
* Windows 8
* Windows Phone 7 and 8
* BlackBerry 5.x+
* WebOS
* Symbian
* Tizen

The PhoneGap is purchased by Adobe, so later the name change to _**Corodova**_.
![PhoneGap](https://github.com/AccelNA/aws-coe/blob/master/contents/images/Phonegap.png)

#### How PhoneGap?
There are different methods are available to deploy your application into the PhoneGap. But here we are following Command Line Interface(CLI). 
The article assume you are already installed NodeJS in your system. Then you can follow the steps to build your first application with PhoneGap.

_**Step 1:**_ First we need to access [http://phonegap.com/](http://phonegap.com/), and choose menu   _**Developer->Install**_ . <br/>

![PhoneGap](https://github.com/AccelNA/aws-coe/blob/master/contents/images/IntroPage.png)<br/>

_**Step 2:**_ Select _**NodeJS**_ command prompt, then execute the command _**npm install -g cordova**_ . The -g represent the cordova node package is installing globally.<br/>
_**Step 3:**_ After the successful installation of corodova package, the next step is to install JDK.For this purpose navigate to [Oracle official page](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). Download ans install _**JDK**_ package.<br>

![PhoneGap](https://github.com/AccelNA/aws-coe/blob/master/contents/images/JDKFORPHONEGAP.png) <br>

_**Step 4:**_ Now the _**JDK**_ is installed successfully. So you need to register the **_bin_** path of **_JDK_**.<br>
![PhoneGap](https://github.com/AccelNA/aws-coe/blob/master/contents/images/phonegapENVPath.png) 

_**Step 5:**_ Install _**Eclipse**_ IDE. You need to configure ADT plugin, For this purpose you can follow this [link](http://developer.android.com/sdk/installing/installing-adt.html).

_**Step 6:**_ Next step is to install _**Winant**_.The winant is the windows installer for Apache ant. You can download Winant from [here](https://code.google.com/p/winant/downloads/detail?name=winant-install-v7.exe&can=2&q=).If you want to check your _**ant**_ is installed correctly, just type _**ant**_ in your command prompt.

_**Step 7:**_ This step shows that to create app in _corodova_. Select node package command prompt. First point to your application directory, then type following command<br/>
   
_**corodova create taskmanager com.example.taskmanager taskmanager**_ <br/>

change to that new created directory. <br>

_**Step 8:**_ Create android platform for running your application. The command _**corodova platform add android**_ is using. The platform is created. For checking your installed platform, Just type _**corodova platform**_.

_**Step 9:**_ Now you can build your application. Type _**corodova build**_ in your opened Nodejs package manager command prompt. It may take few minutes.

_**Step 10:**_ Open your IDE _**Eclispse**_. Select New project as shown below.<br/>
![PhoneGap](https://github.com/AccelNA/aws-coe/blob/master/contents/images/EclipseIDE.png) <br>

_**Step 11:**_ Select your built project.
 
_**Step 12:**_ Your HTML files under _**asset->www**_ folder. Sometime _**www**_ not shows in the list, then you need additional configuration.

_**Step 13:**_ Click right button your project and select _**properties**_. Choose menu as shown below and remove all values under _**Resource filter**_. <br>

![PhoneGap](https://github.com/AccelNA/aws-coe/blob/master/contents/images/ResourceRemove.png) <br>

_**Step 13:**_ Add HTML like index.html, CSS and Javascript files inside this _**www**_ folder.

_**Step 14:**_ Final step is RUN your application as android application as shown below.<br>

![PhoneGap](https://github.com/AccelNA/aws-coe/blob/master/contents/images/Runas%20%20Eclipse.png ) <br>

_**Step 14:**_ Android Emulator will popup with your application.

![PhoneGap](https://github.com/AccelNA/aws-coe/blob/master/contents/images/Final%20result.png) <br>

##<a name="Allow-user-to-create-new-Task"></a>Allow user to create new Task<br>

The intend of this application is to create task with multiple notes. Here we are using ReactJS as front-end and Parse is the back-end service and we are following FLUX architectural pattern.  The UI of this application is given below. 

![Task Manager](https://github.com/AccelNA/aws-coe/blob/master/contents/images/taskmanager.JPG)

###FLUX
Flux is an architecture pattern. We could implement the flux pattern in any programming language or platform.  Flux breaks the  traditional MVC approaches in favor of a uni-directional data flow.  Flux applications have four major parts: Stores, Dispatchers, Views, and Actions. See below.

![FLUX structure](https://github.com/AccelNA/aws-coe/blob/master/contents/images/flux.png)

**Stores**Stores contain the application state and logic. They manage the state of many objects. Dispatcher propagates Actions to Stores, and the Stores registered to listen for those Actions will perform any logic needed to update our Views.

**Dispatcher** The dispatcher is the central hub that manages all data flow in a Flux application. It is basically a registry of callbacks into the stores.

**Views** Here React provides composable components is referred as view. 

**Actions** Actions contain no functionality, but instead describe an event in our application.

###Requirements

You can download [entire source code from here][].

You should install **npm** on your computer.

Run **npm install** from the root project directory using the command line. This will install all dependencies.

To build the project, first run this command: **npm start**.

This performs an initial build and start a watcher process that will update bundle.js. This watcher is based on Browserify and Watchify, and it transforms React's JSX syntax into standard JavaScript with Reactify.

To run the app, simply open the index.html file in a browser  or setup an HTTP server and visit http://localhost/app_name

###Folder structure

![FLUX folder structure](https://github.com/AccelNA/aws-coe/blob/master/contents/images/flux%20app%20folder%20structure.JPG)

###Start up
The bootstrap file of our application is app.js. It takes the TaskManagerApp component and renders it in the root element of the application.
    
    var React = require('react');
    var TaskManagerApp = require('./components/TaskManagerApp.react');
    React.render(
    <TaskManagerApp />,
    document.getElementById('taskmanager')
    );

Then you can check [TaskManagerApp][] file to view React component hierarchy.

###[Form.react.js][]

This component is for creating our form; it includes input elements for Task name, description priority. 


    return ( 
	      <div className="pure-form pure-form-stacked" id="main">
	       <fieldset>
	        <legend><b>Add Task</b></legend>
	        <label>Name</label>
	        <input
		        id="name"
		        onChange={this._onChange}
		        value={this.state.name}
		        autoFocus={true}
		        className="pure-input-1-3"
		      />
		      <label>Description</label>
		     <textarea
		        id="description"
		        onChange={this._onChange}
		        value={this.state.description}
		         className="pure-input-1-3"
		      />
		      <label>Priority</label>
	         <select id="priority" onChange={this._onChange} value={this.state.priority} >
	         	{this.state.priority_opt}
	         </select>	   
	         <label>Notes</label>       
	         <textarea
		        id="note_desc"
		        onChange={this._onChange}
		        value={this.state.note_desc}
		         className="pure-input-1-3"
		      />
		      <button
	          id="save"
	          className="button-secondary pure-button button-xsmall"
	          onClick={this.addNotes}>
	          Add Notes +
	        </button>
	         <Notes />
	        <label className="br10"></label>
	        <button
	          id="save"
	          className="pure-button pure-button-primary"
	          onClick={this.onSave}>
	          Save
	        </button>
	       </fieldset>
	      </div>
    );

Here you can see we use `className` instead of `class`.
In which we are adding another component ‘Notes ‘ for multiple notes. 
`var Notes = require('./Notes.react');`

###[TaskStore.js][]

The application is used back-end operation as a service. For this purpose we have used Parse.
Before going to coding section, we need some configuration. 

**Step 1**: First, we create _**config**_ folder inside _**JS**_ folder. <br>
**Step 2**: Create file, which name is _**ConfigComp.js**_ .<br>
The source code of ConfigComp.js is [available here][] .<br>
**Step 3**: We need to create another file with name _**TaskStore.js**_ inside _JS/Stores_ folder. <br>
The source code of _TaskStore.js_ is available here.
In this file contains all Parse service code.

Here, We have function name is _create()_. Inside function,First we create two tables names are _**TASK**_ and _**Note**_. 
Next line of code is to create object of the TASK table. 

`var taskObject      =   new Task(); ` 

With the help of _taskObject_ we assign value in each field. For  this purpose we have used  _**taskObject.set();**_ . After that Access Control List(ACL) is checking and with the help of `Note` object we have saved all value in data storage part of Parse.

The same procedure is used for update operation. For _**update**_ operation, we have used _**update()**_ function. [The source code are available here][]. 

The parse query function is using as shown below.
`var query = new Parse.Query(Task)`

###[TaskActions.js][]

The payload produced by the TaskAction is provided to the TaskStore through its registered callback. The TaskStore then broadcasts the 'change' event, and the TaskList responds by fetching the new collection of task items from the TaskStore and changing its state. This change in state causes the TaskApp component to call its own render() method, and the render() method of all of its descendants.

##<a name="Conclusion"></a>Conclusion 
Here we have used three technologies. Parse,ReactJs and PhoneGap. The parse is completely takes the control over back-end services,the react play magical role over front-end and PhoneGap bundle all HTML,CSS and Javascript files together and make to run in mobile devices.   


[Introduction to MBaaS]: #Basic-concept-of-MBaaS
[Introduction to Parse]: #Basic-concept-of-Parse
[Parse]: #Basic-concept-of-Parse
[Introduction to ReactJS]: #Basic-concept-of-React-JS
[Introduction to PhoneGap]: #Introduction-to-PhoneGap
[Allow user to create new Task]: #Allow-user-to-create-new-Task
[Conclusion]: #Conclusion
[available here]:https://github.com/AccelNA/react-parse/blob/master/js/config/ConfigComp.js
[is available here]:https://github.com/AccelNA/react-parse/blob/master/js/stores/TaskStore.js
[The source code are available here]:https://github.com/AccelNA/react-parse/blob/master/js/stores/TaskStore.js
[TaskStore.js]:https://github.com/AccelNA/react-parse/blob/master/js/stores/TaskStore.js
[Form.react.js]:https://github.com/AccelNA/react-parse/blob/master/js/components/Form.react.js
[TaskActions.js]:https://github.com/AccelNA/react-parse/blob/master/js/components/TaskAction.react.js
[TaskManagerApp]:https://github.com/AccelNA/react-parse/blob/master/js/components/TaskManagerApp.react.js
[entire source code from here]:https://github.com/AccelNA/react-parse