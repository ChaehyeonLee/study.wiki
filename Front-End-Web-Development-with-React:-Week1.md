## [ 01. Welcome to Front-End Web Development with React ]


### 1.1. Course Outline
- React
- Reactstrap: as a way of styling the views in your React components
- Redux: as a way of structuring the architecture of your React + Redux application
- Fetch: for interacting with the server side from our React application


## [ 02. Full-stack Web Development: The Big Picture ]

### 2.1. Three Tier Architecture. Concerned with UI related issues
- Presentation layer: is concerned with delivering the information to the user
- Business Logic layer: is concerned more about the data, the data validation, the dynamic content processing, and generating the content to be delivered to the user. The business logic layer is also concerned with the rendering of information to the front side, typically in the form of server-side rendering these days.
- Data Access layer: is concerned with how we store and interact with the data. Typically in the form of a database and access this data through an API(Data persistence, data access through an API.)

### 2.2. Traditional Web Development
- Presentation layer: HTML, CSS, JS
- Business Logic layer: Ruby, Python, Java, C++, PHP
- Data Access layer: DBMS

### 2.3. Full Stack JavaScript Development
There is an increasing trend towards using a single language to implement the entire stack, this being Javascript.  
for example, 
- Presentation layer: Single page application using frameworks/Libraries like Angular or React
- Business Logic layer: NodeJS(which is also dependent on JavaScript) and NodeJS modules
- Data Access layer: MongoDB which stores data in the form of JSON documents  
the information exchange between the server side and the client side is usually done using JSON as the format, and the server side supports a REST API endpoint.

## [ 03. Setting up your Development Environment: Git and Node ]
JavaScrip which was designed as a scripting language for the browser, has seen deployment far beyond the browser.  
Node.js has played a significant role in this shift of JavaScript from the browser to the desktop.  

### 3.1. What is Node.js?
- Node.js allows us to bring the power of JavaScript to the desktop.
- Node. js is based on the JavaScript runtime engine that has been built for the Chrome browser.
- Chrome V8 JavaScript engine has been ported from the browser to run on the desktop and support the execution of JavaScript programs on the desktop.
- Node.js is built around an event-driven, non-blocking I/O model which makes it very efficient to run JavaScript programs on the desktop and synchronous JavaScript on the desktop.
- At this moment, we will only talk about node's use as a JavaScript runtime
  - More on server-side use in a later course  
<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/Node_Architecture.png" width="500">
So in this, the Chrome V8 engine is at the bottom layer together with libuv forms the layer that interacts with the underlying computer system to support the execution of JavaScript programs  
On top of it, we have Node Bindings which are also implemented in C++  
At the top layer, you have the Node.js and Standard Library which are all implemented in JavaScript. and this is what enables us to write JavaScript Programs and run them on the desktop. 

### 3.2. Node.js Use Cases
- Utilities written in JavaScript for web development:
  - Bower, Grunt, Gulp, Yeoman etc.
- Server-side Development
  - Web server, Business logic, Database access

### 3.3. Node Package Manager(NPM)
- NPM manages ecosystem of node modules/packages
- When you install Node on your computer, NPM automatically gets installed
- A package contains: JS files, pacakage.json(manifest)

### 3.4. package.json
- The pacakage.json file serves as documentation for what all other packages that your project is dependent upon.
  - for example, when you set up the lite-server for your project, that will be recorded in the package.json file.
  - So that, subsequently, you can also make use of that package in the future.
- It allows you to specify which specific version of a package that your project is dependent on.(using semantic versioning rules)
  - So, even if the package that you depend on changes in the future, you may insist that you want the user to install only a specific version of the package for use within your node application.
- It makes your builds reproducible, which means that when you share your code with others, then they can also do installation all the node modules.

### 3.5. Setting up Node.js and NPM
- ```npm init``` this will enable you to configure your package.json file
- we're goint to install node module called as lite-server. The lite-server will serve up the contents of this folder in a server that it starts up so that you can view the contents in a browser.
- Given that we have an index.html file, if we sum up this folder then it will be a website and you can view the index.html in a browser.  
```npm install lite-server --save-dev``` Because we also want to save the fact that our project is the lite-server, we will save this information in the package.json file. The '--save-dev' option specifies that this lite-server is used for development dependency for our project. If you are installing a node module on which your project is directly dependent on, then you would install it by simply saying '--save' option
- When you finished the installation of lite-server, you can see the 'node_modules/' folder has been created. The files and folders in node_modules/ are just exist there because they are needed for the lite-server
- Open and view the contents of the package.json file. You can find out that "devDependencies" : {"lite-server": "^2.4.0"} is there.("^2.4.0" means "at least version 2.4.0 or higher")
- Why do we need this information here?
  - Later, you will notice that when you store this on an online repository, you don't want to be storing everything in your node modules folder. We will only be storing information of all the files that 'we have created'. The node modules folder can always be recreated by typing 'npm install' at our command prompt and then based upon the devDependencies and dependencies that are listed in the package.json file, all the node modules that your project depends on will automatically be installed.
  - You don't want the node_moudules/ folder or all the subfolder under it to be included in the commit. By writing '.gitignore' file, can exclude some folders or some files from our folder from being checked in into our Git repository. 
- Let's make a couple of edits on 'package.json' so that we will be able to make use of the lite-server to serve up their content.
  - In the option called "scripts", let's add in one more named "start". "start" is a command that npm supports, which enables you to specify a bunch of things that will be started. And after the "test", we are going to add in one more entry called "lite", which I will configure as "lite-server".
```
"scripts": {
  "start": "npm run lite",
  "test": "echo \"Error: no test specified\" && exit 1",
  "lite": "lite-server"
}, 
```
- Now, if I type ```npm start```, whatever that start is configured as in the package.json file. We specified that as "npm run lite" and the "lite" was specified as "lite-server". So, essentially, we are saying "start the lite-server"
- Once I type 'npm start', it will start the lite-server and it'll serve up the contents of this folder.
- Let's change index.html file to
```html
<!DOCTYPE html>
<html>
    <head></head>

    <body>
        <h1>This is a Header</h1>
        <p>This is a paragraph</p>
        <p>This is a second paragraph</p>
        <p>This is the third paragraph</p>
    </body>
</html>
```
  - and save it. An then you would immediately notice that the change that I made to my index.html is reflected into my browser.
  - this provides a very nice way of being able to observe in real time the changes that you make to your code being reflected into your browser.


## [ 04. Introduction to React ]

### 4.1. Why JavaScript Libraries/Frameworks?
- The first thing that we need to realize is that when you complex manipulations of the DOM, especially by fetching data from a server and then update the DOM, it gets fairly complicated using tools like jQuery and plain Vanilla JavaScript. So, that is where the JavaScript libraries and frameworks shine.
- Well defined application architecture:
  - Model-View-Controller / Model-View-View Model / Model-View-Whatever
    - For a full-fledged web application, we will need a structured way of approaching this, and so that is where software engineering paradigms like the Model-View-Controller, Model-View-ViewModel, help us to structure our web application.
  - Binding of model and view: controllers, view models
  - Flux architecture / Redux

### 4.2. Software Library
- Collection of implementations of behavior with a well-defined interface by which the behavior is invoked.
- Reuse of behavior
- Modularity
- e.g., jQuery

### 4. 3. Software Framework
- Abstraction in which software provides generic functionality that can be selectively changed by additional user-written code
- Universal, reusable environment that provides particular functionality as part of a larger software platform.
- e.g., Angular, Ember, Backbone(Ember is the most opinionated among them, Backbone being the least opinionated among these frameworks, and Angular is in between the two.)

### 4.3. Library vs Framework
- a library: is a collection of functions that make it easy for us to implement web applications. So, when you leverage a library for implementing web applications, your code is in charge and then simply calls upon the functions provided by the library in order to accomplish some repeated common behavior.
- a framework: is a particular implementation of a web application where the framework provides generic functionality and your code fills in the details in order to customize that framework for accomplishing the specific application functionality that you want to implement. So, the framework, in this case, takes charge of the overall functionality of your application, and the framework, in turn, calls into your specific code that you implement in order to customize the behavior to accomplish the specific application functionality that you're trying to implement.

### 4.4. Framework
- Hollywood Principle
  - "Don't call us, we'll call you!"
- Inversion of Control
  - The framework takes control of how the application works and then the framework is the one that decides when and where to call your customized code in order to accomplish whatever needs to be done.
- Imperative vs Declarative Programming
  - In an imperative approach, the application designer clearly specifies how the work needs to be accomplished or how the application needs to be executed.
  - Whereas, in the declarative approach, the application designer simply specifies what needs to be accomplished and leaves it up to the framework to decide how the work is going to be accomplished.

### 4.5. JavaScript Frameworks
- Single Page Application
  - Rich Internet Applications
- MVC / MVVM / Model-View-Whatever
  - Data binding, routing
- Scalable, Reusable, Maintanable JS code
- Test driven development

### 4.6. JavaScript Frameworks/Libraries
- Angular
- Ember
- Backbone
- React
- Aurelia
- Meteor
- Polymer
- Knockout
- Vue
- Mercury

### 4.7. What is React?
- A JavaScript library for building user interfaces
- React also states that it uses a declarative approach
- React, indeed, is a component based approach.
  - we encapsulate behaviors into small units called Components.
- Technology stack agnostic
  - React makes no assumptions about the entire technology stack that you're going to use for implementing your Web applications. 
  - React plays well with any technology stack that you can use behind the seats. 
  - React itself concentrates only on the user interface side of the story. and leaves it up to the application designer to decide how they want to implement the architecture and how they want your application to interact with the back-end server.

### 4.8. React Vocabulary
- One-way data flow(especially in the context of the Flux Architecture)
- JSX
- Components
- State
- Props(a way of passing data between the various components)
- Virtual DOM
- Element(which is the smallest unit of building up a React application. A component being a collection of React elements.)
- Flux/Redux(architectures)
- Testing

### 4.9. Exercise(Getting Started with React)
- just like 'npm', 'yarn' is yet another package manager that is very useful especially in the React world.
- Install 'yarn'
  - ```brew install yarn --without-node```
- ```npx create-react-app confusion```
- ```cd confusion```
- ```yarn start```
  - your React application will start up and be served using the built in server that is part of the 'create-react-app' ecosystem.

### 4.10. React Element
- Smallest building blocks of React apps
- Palin JS objects that are
  - Cheap to create
- Components are "made of" elements
  - class App extends Component{ ... }
  - 'Component' is some kind of ES6 class which you are extending to create the app class
  - you can see ```import React, { Component } from 'react';``` at the first line of App.js file
  - in App.js file, there is line like ```export default App;```. And, in index.js file, we import that App as ``` import App from './App'```
  - Also, in index.js file, we can see the line  ```ReactDOM.render(<App />, document.getElementById('root'));```
    - you can interpret the statement saying ReactDOM.render this particular thing(<App />), and then attach it to this DOM element in my index.html page.('root')
  - And then, in the index.html file, you can see the line ```<div id="root"></div>```
    - this is going to be replaced by what is rendered by index.js

### 4.11. Rendering to the DOM
- how do we render the view to the DOM?
- Rendered using ReactDOM. See indexjs
  - ```ReactDOM.render(<App />, document.getElementById('root'));```
- Where is it rendered? See index.html
  - ```<div id="root"></div>```
  - Root DOM node

### 4.12. JSX
- Symtactic extension to JavaScript
  - which enables us to express react elements using HTML-like syntax.
- Shorthand notation to represent JavaScript functions calls that evaluate to JavaScript objects.
- Avoids artificial separation of rendering logic from other UI logic
  - In other frameworks like angular, we separate out the template code from the JavaScript code, and in some way control the templates from within our JavaScript through various expressions and so on.
  - In react, the two are combined together, so you would see a mixture of both the UI logic and the rendering logic written in single file as you saw in the app.js file earlier.
- Many of the standard HTML tags have corresponding react components that are already defined, predefined react components. And hence, we are able to use them freely within our react code.

### 4.13. Embedding Expressions in JSX
- Th fact that you are mixing UI logic with rendering logic means that you should be able to easily embed JavaScript-like expressions into your JSX code.
  - And indeed, that is quite possible with JSX.

### 4.14. Exercise: Configuring your React Application
- The JavaScript part of Bootstrap cannot be directly used together with React. Instead, what we would do in this exercise is configure our React application to used a Bootstrap-based package called as Reactstrap.
  - What Reactstrap supplies is Bootstrap components re-implemented using React components.
- To configure our React application to make use of Bootstrap classes, 
- ```yarn add bootstrap@4.0.0```
- ```yarn add reactstrap@5.0.0 react-popper@0.9.2```
  - These two together will enable us to make use of React components based re-implementation of the various Bootstrap components.
- To configure our React application to make use of Bootstrap, let's go and first open up the index.js file
  - right before the ```import './index.css';```, write ```import 'bootstrap/dist/css/bootstrap.min.css'
  - Note that I am importing Bootstrap first and then the index.css later, So if I add my own customization CSS classes, that can override the default Bootstrap classes if required.
- I'm going to go into the app.js file and then reconfigure my React application to make use of the Bootstrap component.
  - import reactstrap, ```import { Navbar } from 'reactstrap'
  - and, change inside ```<div className="App"> ... </div>``` to ```<Navbar dark color="primary"></Navbar>```
  - So this immediately puts in the Navbar Reactstrap component into my React application.
  - and then, add ```<div>``` and ```<Navbrand>```
```JavaScript
import React, { Component } from 'react';
import logo from './logo.svg';
import { Navbar, NavbarBrand } from 'reactstrap'
import './App.css';

class App extends Component {
  render() {
    return (
      <div className="App">
        <Navbar dark color="primary">
          <div className="container">
            <NavbarBrand href="/">Ristorante Con Fusion</NavbarBrand>
          </div>
        </Navbar>
      </div>
    );
  }
}

export default App;

```

- Save it, and ```yarn start```
- You now see the updated version of my React application



## [ 05. React Components ]

### 5.1. React Components
- We can look at a component as a unit that returns a group of React elements that together render it part of the screen.
  - So, the components acts as a unit for gathering together a bunch of React elements with a common purpose.
- Components enable you to split your UI into multiple independent, reusable pieces.
  - So, components enable us to break down the entire UI into smaller reusable pieces.
- Furthermore, you can easily control what a component renders by supplying inputs to the component.
- Different kinds of components can be defined in React.

### 5.2. Component Conventions
- When you define your own components and add them to React, you should always start the name of the component with a capital letter.
  - This way, the React compiler recognizes that that should be mapped into a corresponding React.createElement(...)
- Tags starting with lowercase letters are treated as DOM tags
  - And then, this triggers React to use some of the Built-in components corresponding to these HTML tags within React.

### 5.3. Exercise: React Components Part1
- download the Exercise Resources 'images.zip' and unzip it.
- make 'assets/' folder under 'public/' and move 'images/' under 'assets/'
- make 'components/' folder under 'src/'
  - I will store all my React Components in this components folder
  - just a convenient way of organizing your components into one single location.
- within this components folder, let's create a new file and name this as 'MenuComponent.js'
- in this 'MenuComponent.js', I'm going to add in my new component.
- The basic structure for a component is  
```JavaScript
import React, { Component } from 'react';

class Menu extends Component {
    constructor(props) {
        super(props);
    }

    render() {
        return (

        );
    }
}

export default Menu;
```
  - ```import React, { Component } from 'react';```: will allow me to create a React Component.
  - ```class Menu extends Component { ... }```: create our new component here as a class component
  - ```constructor(props) {  super(props);  }```: define he constructor and this constructor gets a parameter called props. and I need to supply this props to my super class, this is required whenever you define a class component. 
  - ```render() { ... }```: any component in React, a class component should implement this method called render() which will return the corresponding view for this component.
  - ```export default Menu;```: also, when you create the component, don't forget to export that component from this file, because we would need to import this component wherever we want to make use of it within our application.

- let's decide, what we want to return from this component.(This Menu component is going to construct a list of dishes for my restaurant.)
- I can make use of JavaScript variables( {menu} is the JavaScript variables in this code) inside, my JSX code.
- The state stores properties related to this component that we can make use of.
- 'dishes' property here which consists of 4 JavaScript objects and each JavaScript object has and id, name, image reference, category, label, price, description.
- Now we are going to make use of these in order to construct our list of items in my menu here.
- Also, note that the image field here refers to this assets/images. So, that is why we moved all the PNG files into that folder in our public/ folder.
- ```const menu = this.state.dishes.map;```
  - I'm going to iterate over all the items in my dishes array. So, that is where I use the JavaScript 'map' operator.
  - I'm using an arrow function to define what is going to be returned by this map operator.
  - So, this means that I will be iterating over every dish in the dishes array here. For every dish, I'm going to return a layout for the dish here.
  - Whenever you construct a list of items in React, every item requires a key attribute to be specified for it. The key helps when React is rendering these items on the screen. The key helps React to recognize each one of these elements and while it is updating the screen, so the keys will enable it to identify each of those elements uniquely. 
  - So, that's the reason why whenever you render a list of items, you always give a key properties to each of those items.

- And in app.js, I'm going to ```import Menu from './components/MenuComponent';```
- And add ```<Munu />``` below the '''</Navbar>'''
  - Now, my Menu component will be rendered below the Navbar in my app

- So now, you can see how I have subdivided my UI into two parts.
  - There is this one Menu component.
  - And then on top, you have the Navbar component,
  - which is enclosed inside the app component.
  - which is then rendered by the index.js file here as a single component.
  - So, you can see how one component can be imported into another component and then made use of in the other component in order to construct the overall user interface.

- Also, I am not going to be using any of these CSS classes(App.css) in my React applications. 
  - Just remove all of them from my app.css
  - Which also means that I go to 'app.js' and then change ```<div className="App">``` to ```<div>```

- MenuComponent.js
```JavaScript
import React, { Component } from 'react';
import { Media } from 'reactstrap';

class Menu extends Component {
    constructor(props) {
        super(props);

        this.state = {
            dishes: [
                {
                  id: 0,
                  name:'Uthappizza',
                  image: 'assets/images/uthappizza.png',
                  category: 'mains',
                  label:'Hot',
                  price:'4.99',
                  description:'A unique combination of Indian Uthappam (pancake) and Italian pizza, topped with Cerignola olives, ripe vine cherry tomatoes, Vidalia onion, Guntur chillies and Buffalo Paneer.'                        },
               {
                  id: 1,
                  name:'Zucchipakoda',
                  image: 'assets/images/zucchipakoda.png',
                  category: 'appetizer',
                  label:'',
                  price:'1.99',
                  description:'Deep fried Zucchini coated with mildly spiced Chickpea flour batter accompanied with a sweet-tangy tamarind sauce'                        },
                  {
                    id: 2,
                    name:'Vadonut',
                    image: 'assets/images/vadonut.png',
                    category: 'appetizer',
                    label:'New',
                    price:'1.99',
                    description:'A quintessential ConFusion experience, is it a vada or is it a donut?'                        },
                 {
                    id: 3,
                    name:'ElaiCheese Cake',
                    image: 'assets/images/elaicheesecake.png',
                    category: 'dessert',
                    label:'',
                    price:'2.99',
                    description:'A delectable, semi-sweet New York Style Cheese Cake, with Graham cracker crust and spiced with Indian cardamoms'                        }
                 ],
        };
    }

    render() {

        const menu = this.state.dishes.map((dish) => {
            return (
                <div key={dish.id} className="col-12 mt-5">
                    <Media tag="li">
                        <Media left middle>
                            <Media object src={dish.image} alt={dish.name} />
                        </Media>
                        <Media body className="ml-5">
                            <Media heading>{dish.name}</Media>
                            <p>{dish.description}</p>
                        </Media>
                    </Media>
                </div>
            );
        });

        return (
            <div className="container">
                <div className="row">
                    <Media list>
                        {menu}
                    </Media>
                </div>
            </div>
        );
    }
}

export default Menu;
```
- App.js  
```JavaScript
import React, { Component } from 'react';
import logo from './logo.svg';
import { Navbar, NavbarBrand } from 'reactstrap'
import Menu from './components/MenuComponent';
import './App.css';

class App extends Component {
  render() {
    return (
      <div>
        <Navbar dark color="primary">
          <div className="container">
            <NavbarBrand href="/">Ristorante Con Fusion</NavbarBrand>
          </div>
        </Navbar>
        <Menu />
      </div>
    );
  }
}

export default App;

```
- In this exercise, we have seen how easy it is for us to add our own component into our React application and then construct the UI off the component using several other React elements and several other components that we imported from Reactstrap and then laid out content on the screen.
- We have also seen how we can make use of the state of a component to store some data and then make use of that when we construct the UI for the component as we have seen in this exercise.

### 5.4. State
- Each component can store its own local information in its "state"
  - Private and fully controlled by the component
  - Can be passed to it's children through the use of 'props'
- In react, only class components can have local state
  - So, if in a particular component you need to store the state, you need to implement that component as a class component.
- The state information is usually in the constructor of the class component.
  - So, when you declare the constructor, you would initialize a variable called 'this.state' which is a JavaScript object which contains all the state for this component.
- If you need to update the state of a component, you cannot directly go and update the state by changing the property values.
  - Instead, any update to a state of the component has to be done through the use of that 'this.setState' method.
  - Never change the state by doing something like this ```this.state.selectedDish = dish;```

### 5.5. Props
- JSX attributes are passed into a component as a single object
  - Available in the component as "props"
  - Can pass in multiple attributes
  - Cannot modify props within the component
- Examples:
  - <Menu dishes={this.state.dishes} />
    - Here the dishes are available as props within the Menu Component and can be accessed as this.props.dishes
  - <Dishdetail dish = {this.state.dish} comments={this.state.comments} />
    - Here dish is available as props within the Dishdetail Component and can be accessed as this.props.dish, and comments as this.props.comments

### 5.6. Handling Events
- Handling events is similar to the way you handle events on DOM elements:
  - Use camelCase to specify events
  - Pass function as the event handler
- Example:
  - <Card onClick={() => this.onDishSelect(dish)}>
  - if you don't have any parameters or data to be passed back to the event handler. then you can simply say this.onDishSelct instead of defining it as the arrow function.

### 5.7. Lifting State Up
- For example, if several components have a shared state and any change to the state needs to be automatically seen by all these components, then it is better to move the state to a common ancestor of all these components, and ensure that any state changes will be sent back up to that common ancestor.
- Changes to data in one component needs to be reflected to another component and this is where by lifting the state up makes it more convenient for you to handle this.

### 5.8. Lists and Keys
- Lists are handled similar to JavaScript
- for example, if you have an array, and you want to iterate over all the items in the array and then convert it into a list, you can easily do that using the map (JavaScript function).
- Keys should be given to elements inside the array
  - Help identify which items have changed, are added or removed.
  - As you recall, react only modifies those parts of the DOM tree that need to be updated.

### 5.9. Exercise: React components Part2
- As a first step in this exercise, I'm going to remove these dishes from 'this.state' then move it into a separate file, so that my code looks more cleaner and better organized.
- Furthermore, I'm going to lift the state information up to the App component.
- So, to do that, going to the 'src/' folder, I'm going to create a new subfolder in there named, 'shared/' subfolder
- I'm going to use the 'shared/' subfolder to store all the information that is shared among various components in my React Application that I'm designing.
- In shared/, I'm going to create a new file named 'dishes.js'. And paste all of the information about the dishes in the form of an array. And then export it from this dishes.js file
- 'dishes.js' for example,
```JavaScript
export const DISHES =
    [
        {
        id: 0,
        name:'Uthappizza',
        image: 'assets/images/uthappizza.png',
        category: 'mains',
        label:'Hot',
        price:'4.99',
        description:'A unique combination of Indian Uthappam (pancake) and Italian pizza, topped with Cerignola olives, ripe vine cherry tomatoes, Vidalia onion, Guntur chillies and Buffalo Paneer.',
        comments: [
            {
            id: 0,
            rating: 5,
            comment: "Imagine all the eatables, living in conFusion!",
            author: "John Lemon",
            date: "2012-10-16T17:57:28.556094Z"
            },
            {
...
```
- Now, go into the App.js file and then, lift the state into the App.js file
  - ```import { DISHES } from './shared/dishes';```
  - and we need to define the state
  - as you recall, in order to store the state, you need to define the state in the constructor of the class component.
  - So, now my state information that contains all the dishes is lifted into the App.js file.
  - And I can make this available to the menu component through props from the App.js
  - and then make those dishes available as props to the Menu component.
  - ```<Menu dishes={this.state.dishes} />```
  - So, this way, the dishes that I have defined in the state for my App component is now made available as props to my Menu component.
  - App.js
```JavaScript
import React, { Component } from 'react';
import logo from './logo.svg';
import { Navbar, NavbarBrand } from 'reactstrap'
import Menu from './components/MenuComponent';
import './App.css';
import { DISHES } from './shared/dishes';

class App extends Component {

  constructor(props) {
    super(props);

    this.state = {
      dishes: DISHES
    };
  }

  render() {
    return (
      <div>
        <Navbar dark color="primary">
          <div className="container">
            <NavbarBrand href="/">Ristorante Con Fusion</NavbarBrand>
          </div>
        </Navbar>
      <Menu dishes={this.state.dishes} />
      </div>
    );
  }
}

export default App;
```
  - and then, in MenuComponent, change ```const menu = this.state.dishes.map((dish) => {``` to ```const menu = this.props.dishes.map((dish) => {```

- Now, to render my dish information in a different way, let's use 'Card' object, instead of Media object form reactstrap.
  - MenuComponent.js
```JavaScript
import React, { Component } from 'react';
import { Card, CardImg, CardImgOverlay, CardText, CardBody, CardTitle } from 'reactstrap';

class Menu extends Component {
    constructor(props) {
        super(props);

        this.state = {
        }
    }

    render() {

        const menu = this.props.dishes.map((dish) => {
            return (
                <div key={dish.id} className="col-12 col-md-5 m1">
                    <Card>
                        <CardImg width="100" src={dish.image} alt={dish.name} />
                        <CardImgOverlay>
                            <CardTitle>{dish.name}</CardTitle>
                        </CardImgOverlay>
                    </Card>
                </div>
            );
        });

        return (
            <div className="container">
                <div className="row">
                    {menu}
                </div>
            </div>
        );
    }
}

export default Menu;
```
- Now, what I'm gong to do is, if I click on any one of these, I want to show the details of that particular dish down below here.
- So, now, I need a way of responding to clicks on this.
  - This is where we're going to use the onClick
  - going back to my Menu component, in the state of Menu component, I'm going to introduce a new property called 'selectedDish: null' which I will assign as null initially.
  - So, the selectedDish is null initially which means that I haven't selected any dish.
  - Now, whenever I click on any one of these dishes, then I will make the dish information become equal to the selectedDish.
  - To do that, let me go into the Card and then for that card, I'm going to introduce the onClick method.
  - ```<Card onClick={() => this.onDishSelect(dish)}>```
  - When I click on the Card, that Card information is passed into this method called onDishSelect.
  - Also, when the dish is selected, I want to render the details of the dish. So I'm going to add renderDish(dish) { ... } method.
  - MenuComponent.js
```JavaScript
import React, { Component } from 'react';
import { Card, CardImg, CardImgOverlay, CardText, CardBody, CardTitle } from 'reactstrap';

class Menu extends Component {
    constructor(props) {
        super(props);

        this.state = {
            selectedDish: null
        }
    }

    onDishSelect(dish) {
        this.setState({ selectedDish: dish})
    }

    renderDish(dish){
        if (dish != null) {
            return(
                <Card>
                    <CardImg width="100" src={dish.image} alt={dish.name} />
                    <CardBody>
                        <CardTitle>{dish.name}</CardTitle>
                        <CardText>{dish.description}</CardText>
                    </CardBody>

                </Card>
            );
        }
        else {
            return(
                <div></div>
            )
        }
    }

    render() {

        const menu = this.props.dishes.map((dish) => {
            return (
                <div key={dish.id} className="col-12 col-md-5 m1">
                    <Card onClick={() => this.onDishSelect(dish)}>
                        <CardImg width="100" src={dish.image} alt={dish.name} />
                        <CardImgOverlay>
                            <CardTitle>{dish.name}</CardTitle>
                        </CardImgOverlay>
                    </Card>
                </div>
            );
        });

        return (
            <div className="container">
                <div className="row">
                    {menu}
                </div>
                <div className="row">
                    {this.renderDish(this.state.selectedDish)}
                </div>
            </div>
        );
    }
}

export default Menu;
```
- In this exercise, we have seen several things.
- We have seen how we can lift the state up to a higher level component 
- and then pass the state information down to the child component using props.
- We also saw how we can respond to events, in this case, the onClick event on any card in the UI,
- and how we render the details of the dish using the card component from reactstrap

### 5.10. React Component Lifecycle
- Every Class Component has a life cycle associated with it.
- Each React component, as in when it is required, will be created by React and then added into the DOM of your entire application.
- So, every time a React component needs to be included into your applications view, then the component that hosts the specific part of the view will be created and added into the overall React component hierarchy.
- So, a component passes through what we call as life cycle for the component.
- Initially, the component doesn't exist. Then the component gets created and then once it is created, then it can be mounted into your React application at an appropriate point in the hierarchy of components.
- Then it will exist at that point for a period of time and then subsequently, maybe you no longer require that view, and so at that point, the component can be removed from this hierarchy.
- So, that will be an unmounting of the component.
- creation-> mounting-> existing in the hierarchy(and updating if the view of the component needs to be updated)-> unmounting-> disappearing at that point
- In every stage of this life cycle, React provides several life cycle hooks or life cycle methods that can be invoked to perform certain operations.

### 5.11. Mounting Lifecycle Methods
- Called when an instance of a component is being created and inserted into the DOM:
  - constructor()
  - getDerivedStateFromProps()
  - render()
  - componentDidMount()
- with the React 16.3, componentWillMount() method has been deprecated and you're no longer advised to use this method.
- From 17.0 onward this method will be completely removed from React.
- You can see these methods are actually called with using console.log(), like this. MenuComponent.js
```JavaScript
import React, { Component } from 'react';
import { Card, CardImg, CardImgOverlay, CardText, CardBody, CardTitle } from 'reactstrap';

class Menu extends Component {
    constructor(props) {
        super(props);

        this.state = {
            selectedDish: null
        }
        console.log('Menu Component constructor is invoked');
    }

    componentDidMount() {
        console.log('Menu Component componentDidMount is invoked');
    }

    onDishSelect(dish) {
        this.setState({ selectedDish: dish})
    }

    renderDish(dish){
        if (dish != null) {
            return(
                <Card>
                    <CardImg width="100" src={dish.image} alt={dish.name} />
                    <CardBody>
                        <CardTitle>{dish.name}</CardTitle>
                        <CardText>{dish.description}</CardText>
                    </CardBody>

                </Card>
            );
        }
        else {
            return(
                <div></div>
            )
        }
    }

    render() {

        const menu = this.props.dishes.map((dish) => {
            return (
                <div key={dish.id} className="col-12 col-md-5 m1">
                    <Card onClick={() => this.onDishSelect(dish)}>
                        <CardImg width="100" src={dish.image} alt={dish.name} />
                        <CardImgOverlay>
                            <CardTitle>{dish.name}</CardTitle>
                        </CardImgOverlay>
                    </Card>
                </div>
            );
        });

        console.log('Menu Component render is invoked');

        return (
            <div className="container">
                <div className="row">
                    {menu}
                </div>
                <div className="row">
                    {this.renderDish(this.state.selectedDish)}
                </div>
            </div>
        );
    }
}

export default Menu;
```
### 5.12. React Developer Tools(react-devtools)
- https://github.com/facebook/react-devtools
- This will be very useful as you're developing your React application.
- Because when your React application gets created and rendered, you can easily watch various aspects of your React application including the DOM hierarchy, which will enable you to check for any errors.
## [ 06. Assignment 1:React Components ]
- task1: to move the display of the selected dish into its own component
- task2: to show the details of the dish using a Card component
- task3: to show the list of comments about the selected dish as shown here.
## [ 07. Ideation ]