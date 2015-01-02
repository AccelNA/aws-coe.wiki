In this tutorial we will build simple web APP and it's name is **Task Manager** with React JS and Parse. The purpose of this application is to create new task and add multiple notes to these particular task.
###Table of Contents  
* [Introduction to MBaaS][]
* [Introduction to Parse][]
* [Introduction to ReactJS][]
* [Allow user to create new Task][]
* [Conclusion][]

##<a name="Basic-concept-of-MBaaS"></a>Introduction to MBaaS
### What is MBaas?
**_Mobile Backend As A Service_**(MBaaS) is also known as **_Backend As A service_**. MBaaS is basically cloud computing category and which should be easy for developer setup backend operations. Some essential backend operations are _cloud based data storage_, _user management_, _push notification_ and _file management_. All these backend operations consider as service and provides full abstract layer on all these features. MBaaS is not a new idea. It is gradually grow up from Infrastructure As A Service(**IaaS**), Platform As A Service(**PaaS**). Some other backend service like _analytics_, _locations_, _messaging_ and _crash reporting_ also consider as a service in MBaaS.
### Why MBaaS?
  Web and mobile App require some similar set of operations on the backend like push notification, data storage, file management and user management. When a developer is begin to developing an App should need to redevelop each of these operation one by one. Developer can avoid all these repeat operation by MBaaS.
Then also App development team need to  
* Reduce the development cost.
* Reduce the development time. 
* Reduce maintenance cost.
* Reduce Time To Market(TTM).
* Improve quality.
* Handle security.
* Handle App growth.<br>

**MBaaS assure lot of business benefits.<br>**
1. Backend infrastructure and integration layer are pre-build. So developer can quickly build their App.<br>
2. Due to cloud storage MBaaS provides high Scalability.<br>
3. Better App with performance.<br>
4. More margin and Profit.<b>
### How MBaaS?
There is no single provider meet all of you requirement but some common features are available most of MBaaS provider. We have lot of MBaas providers available in market like <a name='parse'></a>_**Parse**_, _**Kinvey**_, _**Cloud Mine**_ and _**BAASBox**_ etc. MBaaS Providers providing SDKs and APIs that work for App development on multiple platform. 

##<a name="Basic-concept-of-Parse"></a>Introduction to Parse<br>
Parse is the one of the MBaaS provider, Which was launched in 2011. Parse is a platform for developer build on Amazon Web Services(AWS).   
### What is Parse?
Parse is MBaaS provider, Which allow mobile App developer to forget server maintenance, Push notification, Analytics, Data storage and social integration. Parse offers MBaaS for Android, IOS, Windows phone and Web application. Different functionality offer by Parse are:
* Data storage/File Storage
* Push notification
* User management
* Geo location support
* Social integration(Facebook and Twitter). <br>

### How Parse?
Parse provide rich set of SDKs and well written document available. Developer can easy to download and integrate with application. First, You need to register on free or paid plane (https://www.parse.com) based on your needs. Download and install Parse provided SDKs. In this tutorial will guide you through todo application based on Javascript SDK. You will note that the entire application is simple static file.This is the beauty of Parse application. No need to bother about backend services.  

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
A component is the smallest possible part of a group of DOM. We can break down our application into smaller components like header, menu, title, form, listing, footer etc. This helps to keep easily maintainable and reusable. We can use the _** createClass **_ method to create custom component classes.  After that we can render it to our document using the _** render **_ method. 
#### Virtual DOM
The virtual DOM concept is an internal implementation, which makes out it’s amazing rendering performance. When something changes, the suitable object in the tree is marked as dirty. Then when React is finished handling events, all dirty objects and their children get recreated.  It then finds the differences between the new tree and the old one using React’s diff algorithm, and updates the DOM.
#### JSX
JSX allows you to initialize React components by using an HTML-like syntax directly in your code. It is converted into JavaScript before being interpreted by the browser. JSX is completely optional ,we can also use regular JavaScript. We include /** @jsx React.DOM */ pragma at the beginning of your file! This tells JSX to process the file for React.
##### PROPS
We can use attributes in components is called props, short for properties. These are available in our component as this.props. They are passed from the parent and are owned by the parent. These are immutable.
##### State
To implement interactions, we have a state to the component . State is set using the setState method, triggers UI updates.
#### Component Specifications
##### render
The render method analyze this.props and this.state and return a single child component.
##### getInitialState
This executes once during the lifecycle of the component and sets up the initial state of the component.
##### getDefaultProps
To get the default props if the parent hasn't passed it. This invoked once and cached when the class is created.
#### Lifecycle Methods
*componentWillMount – Invoked once, on both client & server before rendering occurs.
*componentDidMount – Invoked once, only on the client, after rendering occurs.
*shouldComponentUpdate – Return value determines whether component should update.
*componentWillUnmount – Invoked before unmounting a component.
### Why ReactJS?
Accessing the DOM is still the slowest part of a modern web application; here is the significance of ReactJS. Its virtual DOM concept powers amazing rendering performance. It offers you the ability to create your own components, it keep easily maintainability and reusability. We can use React JS along with other JS frameworks such as angular, backbone and jQuery. We can run react js both on client side and on server side.
 #### Who Uses React.js??
* Instagram.com  
* Facebook.com
* Khan Academy  
* Sberbank
* The New York Times’s 2014 Red Carpet Project 


##<a name="Allow-user-to-create-new-Task"></a>Allow user to create new Task<br>
##<a name="Conclusion"></a>Conclusion

[Introduction to MBaaS]: #Basic-concept-of-MBaaS
[Introduction to Parse]: #Basic-concept-of-Parse
[Parse]: #Basic-concept-of-Parse
[Introduction to ReactJS]: #Basic-concept-of-React-JS
[Allow user to create new Task]: #Allow-user-to-create-new-Task
[Conclusion]: #Conclusion