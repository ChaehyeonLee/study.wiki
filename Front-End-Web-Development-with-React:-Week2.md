## [ 1. React Component Types ]

### 1.1 Component Types
- Can be classified based how they are used(informal ways of classifying the components)
  - Presentational vs Container
    - Presentational: that are purely responsible for rendering the view based on the props that they are passed in
    - Container: that simply make use of presentational components and pass props to them and they are responsible for storing the state
  - Skinny vs Fat
    - Skinny: purely responsible for rendering the view
    - Fat: having a lot more information being tracked there in the form of state
  - Dumb vs Smart
  - Stateless vs Stateful
- You begin to see that they can view components as of two kinds

### 1.2. Presentational Components
- Mainly concerned with rendering the **"view"**
  - How things look(markup, styles)
- Render the view based on the data that is passed to them in props
- **Do not maintain their own local state**
  - Can be relaxed to maintain **only UI state** than data

### 1.3. Container Components
- Responsible for making things work
  - Data fetching, state updates
- Make use of presentational components for rendering 
  - Can wrap presentational components in wrapping divs
- Provide the data to the presentational components
- Maintain state and communicate with data sources

### 1.4. React Component Lifecycle
- React Component goes through the following lifecycle stages:
  - Mounting
  - Updating
  - Unmounting
- Several lifecycle methods available in each stage

### 1.5. Updating Lifecycle Methods
- Called when a component is being **re-rendered**
  - Can be caused by **changes to props or state**
  - getDerivedStateFrom Props()
  - shouldComponentUpdate()
  - render()
  - getSnapshotBeforeUpdate()
    - for example, when you have scrollbar in a component and you are scrolling, and you want to remember the position of the scroll at the point so that when the component re-renders then you will retain that scrolling position.
  - componentDidUpdate()
- Two methods that are now **deprecated** starting with React Version 16.3:
  - componentWillReceiveProps() and componentWillUpdate()
- If we include "console.log("~~~Text~~~");" to each lifecycle method, we can see the order of them
```
MenuComponent.js:5 Menu Component constructor invoked
MenuComponent.js:14 Menu Component render invoked
DishdetailComponent.js:67 Dishdetail Component render invoked
MenuComponent.js:10 Menu Component componentDidMount invoked
DishdetailComponent.js:10 Dishdetail Component componentDidMount invoked
```
  - Now you are wondering why the Menu Component's componentDidMount was called after the DishDetail Component render was invoked
  - This was invoked because we had included the DishDetail component into the Menu component's render method. So the Dish Detail Component has to be created and then its render method has to be invoked. And then at that point, the Menu component finishes mounting into the DOM.
- Now, let's click on one of the items in the menu,
```
MenuComponent.js:14 Menu Component render invoked
DishdetailComponent.js:67 Dishdetail Component render invoked
DishdetailComponent.js:14 Dishdetail Component componentDidUpdate invoked
```
  - Earlier, the DishDetail component was attached, but the DishDetail component was not rendering anything, it was rendering an empty dev.
  - But when we selected a dish, that selected dish gets rendered in to the view there
  - One more time, let me click on another item, and then you would see that the sequence is still maintained.

### 1.6. Class Components
- Extend React.Component to get class components
- Need to implement the render() method that returns the view
- Can have local state
- Lifecycle hooks
- But if your component is very **simple** and doesn't require this much of elaborate implementation, there's a much simpler way of implementing React Components. It's called as **Functional Components.**

### 1.7. Functional Components
- Simplest way to define React components
- JavaScript function that returns a React element, or a collection of React elements that define the view
- **Simply receives a "props" object as a parameter**
- **Cannot have local state or access lifecycle hooks**
- Now, let's change our MenuComponent.js and DishdetailComponent.js into Functional Components
- MenuComponents.js
```JavaScript
import React from 'react';
import { Card, CardImg, CardImgOverlay, CardTitle } from 'reactstrap';

    function RenderMenuItem({ dish, onClick}) {
        return (
            <Card onClick={() => onClick(dish.id)}>
                <CardImg width="100" src={dish.image} alt={dish.name} />
                <CardImgOverlay>
                    <CardTitle>{dish.name}</CardTitle>
                </CardImgOverlay>
            </Card>
        );
    }

    const Menu = (props) => {
        const menu = props.dishes.map((dish) => {
            return (
                <div key={dish.id} className="col-12 col-md-5 m-1">
                    <RenderMenuItem dish={dish} onClick={props.onClick} />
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


export default Menu;
```
- DishdetailComponent.js
```JavaScript
import React from 'react';
import { Card, CardImg, CardText, CardBody, CardTitle } from 'reactstrap';

    function RenderDish({dish}) {
        return(
            <div className="col-12 col-md-5 m-1">
                <Card>
                    <CardImg width="100" src={dish.image} alt={dish.name} />
                    <CardBody>
                        <CardTitle>{dish.name}</CardTitle>
                        <CardText>{dish.description}</CardText>
                    </CardBody>
                </Card>
            </div>
        );
    }

    function RenderComments({comments}){
        if (comments != null){
            let comms = comments.map((comm, i) => {
                let date = new Intl.DateTimeFormat('en-US', {
                    year:'numeric',
                    month: 'short',
                    day: '2-digit'
                }).format(new Date(Date.parse(comm.date)))
                
                return (
                        <ul key={comm.id} className="list-unstyled">
                            <li className="comment">{comm.comment}</li>
                            <li className="author">-- {comm.author}, {date}</li>
                        </ul>
                    );
                })
            
            
            return (
                <div className="col-12 col-md-5 m-1">
                    <h4>Comments</h4>
                    <div>{comms}</div>
                </div>
                
            );
        }
        else {
            return(
                <div></div>
            )
        }
    }


    const DishDetail = (props) => {

        console.log('Dishdetail Component render invoked');

        if (props.dish != null) {
            return (
                <div className="container">
                    <div className="row">
                        <RenderDish dish={props.dish} />
                        <RenderComments comments={props.dish.comments} />
                    </div>
                </div>
                
            );
        } else {
            return (
                <div></div>
            );
        }

        
    }

export default DishDetail;
```
## 2. React Router
### 2.1. Virtual DOM
- Browser DOM is a browser object
  - When you render something in your web page, the Browser DOM is built up, and so any changes that you want to make to your web page will be effected when you make changes to the Browser DOM.
- Virtual DOM is a React object
  - A lightweight representation of the Browser DOM
  - In-memory tree data structure of plain JS objects
    - Manipulations extremely fast compared to modifying the browser DOM
    - When you change anything in the Browser DOM, you need to go and re-render the web page allover again
    - Any changes are reflected at the Virtual DOM first. And then, after that, we will see how the Browser DOM gets manipulated.
  - Created completely from scratch on every setState

### 2.2. Virtual DOM Diffing and Re-rendering
- Not all components make it affected by changes to the state of your application.


<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/Virtual_DOM_Diffing_and_Re-rendering.png" width="500">


- Three components are marked with red color are the ones that have been affected by a change in the state for my React application.
- That means, you will have to re-render your view in the browser
- That means, you will need to manipulate the Browser DOM
- The React application will compare the differences between the previous version of the DOM and the current modified version of the DOM. To notice which parts of the Virtual DOM tree have changed, then you know which of the components need to be re-rendered.
- These three red components are effected due to the change in the state, then it may result in re-rendering of all those nodes that are marked in purple to the right of this picture. So, only that part of the DOM tree may have to be re-rendered.

### 2.3. Updating the DOM
- Diffing algorithm will detect those nodes that are changed
  - Updates the entire sub-tree if diffing detects that two elements are of different types
  - Using "key" you can hint child elements as stable
    - No need to re-render where keys do not change
    - In case of rendering multiple items, for example, in a list, you can use the key attribute in the list items in order to indicate which child elements are stable.
    - Indeed, that is the reason when we rendered list, we always supply the key attribute to each list item.
  - React Fiber: new reconciliation algorithm in React 16
    - Incremental rendering
    - It is a lot more faster in performing the diffing and identifying what needs to be changed in the Browser DOM to update the views.

### 2.4. Exercise: Header and Footer
- We will add in Font Awesome based icons to your React application, and also add in a header and footer for our application so that it gets a nice, clean structure for the views within our application.
- ```yarn add font-awesome@4.7.0```
- ```yarn add bootstrap-social@5.1.1``` which allows us to create social media buttons in our application.
- and then, in index.js file import those two(font-awesome, bootstrap-social)
```JavaScript
import React from 'react';
import ReactDOM from 'react-dom';
import 'bootstrap/dist/css/bootstrap.min.css';
import 'font-awesome/css/font-awesome.min.css';
import 'bootstrap-social/bootstrap-social.css';
import './index.css';
import App from './App';
import * as serviceWorker from './serviceWorker';

ReactDOM.render(<App />, document.getElementById('root'));

// If you want your app to work offline and load faster, you can change
// unregister() to register() below. Note this comes with some pitfalls.
// Learn more about service workers: http://bit.ly/CRA-PWA
serviceWorker.unregister();
```
- Now, we will add in a header component and footer component. The reason for adding a header and footer component is, so that all our pages in our application get the same header and footer.
- I'm going to move the Navbar from MainComponent into the header.
- HeaderComponent.js
```
import React, { Component } from 'react';
import { Navbar, NavbarBrand, Jumbotron } from 'reactstrap'


class Header extends Component {
    render() {
        return(
            <React.Fragment>
                <Navbar dark>
                    <div className="container">
                        <NavbarBrand href="/">Ristorante Con Fusion</NavbarBrand>
                    </div>
                </Navbar>
                <Jumbotron>
                    <div className="container">
                        <div className="row row-heaer">
                            <div className="col-12 col-sm-6">
                                <h1>Ristorante Con Fusion</h1>
                                <p>We take inspiration from the World's best cuisines, 
                                    and created a unique fusion experience, 
                                    Our lipsmacking creations will tickle your culinary senses!
                                </p>
                            </div>
                        </div>
                    </div>
                </Jumbotron>
            </React.Fragment>
        );
    }
}

export default Header;
```
  

  - In here, we can make use of what is called as React fragment which enables us to group together a bunch of React elements and then return it.
    - ```<></>```is the short form syntax for using the React fragment. (But, from the fragments documentation in the React site, it says the Short syntax may not be understood by all the popular browsers. So we used Long syntax)
    - The long form would be ```<React.Fragment></>```
    - Their alternative is to use a 'div' to enclose all the React elements.
    - If you use a 'div' that will add in one more node into our DOM.
    - By using the React fragment, you don't add in an extra node into the DOM. You just add in the React elements directly into the DOM.
  - Now, I'm going to cut out ```import { Navbar, NavbarBrand } from 'reactstrap'``` and then move it into the HeaderComponent.
  - Also, move the <Navbar> from MainComponent to HeaderComponent.
  - and remove the ```color="primary"``` from the Navbar. Because I'm going to define my own CSS classes.
  - ```import { Navbar, NavbarBrand, Jumbotron } from 'reactstrap'``` import one more reactstrap component. The Jumbotron allows me to specify some information that can be displayed at the top in my header.

- And then, add in the FooterComponent.js file
- FooterComponent.js
```JavaScript
import React from 'react';

function Footer(props) {
    return(
    <div className="footer">
        <div className="container">
            <div className="row justify-content-center">             
                <div className="col-4 offset-1 col-sm-2">
                    <h5>Links</h5>
                    <ul className="list-unstyled">
                        <li><a href="#">Home</a></li>
                        <li><a href="#">About</a></li>
                        <li><a href="#">Menu</a></li>
                        <li><a href="contactus.html">Contact</a></li>
                    </ul>
                </div>
                <div className="col-7 col-sm-5">
                    <h5>Our Address</h5>
                    <address>
		              121, Clear Water Bay Road<br />
		              Clear Water Bay, Kowloon<br />
		              HONG KONG<br />
		              <i className="fa fa-phone fa-lg"></i>: +852 1234 5678<br />
		              <i className="fa fa-fax fa-lg"></i>: +852 8765 4321<br />
		              <i className="fa fa-envelope fa-lg"></i>: <a href="mailto:confusion@food.net">
                         confusion@food.net</a>
                    </address>
                </div>
                <div className="col-12 col-sm-4 align-self-center">
                    <div className="text-center">
                        <a className="btn btn-social-icon btn-google" href="http://google.com/+"><i className="fa fa-google-plus"></i></a>
                        <a className="btn btn-social-icon btn-facebook" href="http://www.facebook.com/profile.php?id="><i className="fa fa-facebook"></i></a>
                        <a className="btn btn-social-icon btn-linkedin" href="http://www.linkedin.com/in/"><i className="fa fa-linkedin"></i></a>
                        <a className="btn btn-social-icon btn-twitter" href="http://twitter.com/"><i className="fa fa-twitter"></i></a>
                        <a className="btn btn-social-icon btn-google" href="http://youtube.com/"><i className="fa fa-youtube"></i></a>
                        <a className="btn btn-social-icon" href="mailto:"><i className="fa fa-envelope-o"></i></a>
                    </div>
                </div>
            </div>
            <div className="row justify-content-center">             
                <div className="col-auto">
                    <p>© Copyright 2018 Ristorante Con Fusion</p>
                </div>
            </div>
        </div>
    </div>
    )
}

export default Footer;
```

- After finish writing HeaderComponent.js and FooterComponent.js, we are going to import those two to the MainComponent and use it.  
MainComponent.js

```JavaScript
import React, { Component } from 'react';
import Menu from './MenuComponent';
import DishDetail from './DishdetailComponent';
import Header from './HeaderComponent';
import Footer from './FooterComponent';
import { DISHES } from '../shared/dishes';

class Main extends Component {

  constructor(props) {
    super(props);

    this.state = {
      dishes: DISHES,
      selectedDish: null
    };
  }

onDishSelect(dishId) {
    this.setState({ selectedDish: dishId});
}

render() {
    return (
      <div>
        <Header />
        <Menu dishes={this.state.dishes}
            onClick={(dishId) => this.onDishSelect(dishId)} />
        <DishDetail dish={this.state.dishes.filter((dish) => dish.id === this.state.selectedDish)[0]} />
        <Footer />
      </div>
    );
  }
}

export default Main;
```
- Let's apply a few CSS classes so that our header and footer come to life with vibrant colors.
- App.css
```css
.row-header{
    margin:0px auto;
    padding:0px auto;
}

.row-content {
    margin:0px auto;
    padding: 50px 0px 50px 0px;
    border-bottom: 1px ridge;
    min-height:400px;
}

.footer{
    background-color: #D1C4E9;
    margin:0px auto;
    padding: 20px 0px 20px 0px;
}
.jumbotron {
    padding:70px 30px 70px 30px;
    margin:0px auto;
    background: #9575CD ;
    color:floralwhite;
}

address{
    font-size:80%;
    margin:0px;
    color:#0f0f0f;
}

.navbar-dark {
    background-color: #512DA8;
}
```
### 2.5. React Router
- Collection of navigational components
  - Enables navigation among views(pages)
  - Router components, Route matching components and Navigation components
- Uses a browser-based bookmarkable URLs as an instruction to navigate to a client-generated view in your web app
  - Can also pass along optional parameters
- Even though your web application occupies one single page, internally, the views can be navigated amongst each other. And the navigation is effected by the use of bookmarkable URLs.

### 2.6. Web App Routing
- Install react-router-dom : This makes available to us a Router Component
- Router Component: <BrowserRouter> (one of the router components)
  - Creates specialized history object
    - that enables us to navigate among the pages just like the way we navigate among the various pages in a website.
  - Also <HashRouter> if you are using a static file server
    - Which enables you to do navigations to URLs that contain hashes.
    - In our application, we'll be using plain URLs without the hash. So, that's why I will apply that BrowserRouter component
  - Enclose your app in BrowserRouter

### 2.7. Route Matching
- The URLs are a way of identifying which view to navigate to.
- Route matching components: <Route> and <Switch>
  - <Route>'s **path prop** enables specification of the current location's pathname
  - <Route>'s **component prop** specifies the corresponding view for the location
  - Using **exact attribute** ensures that the path must be exactly matched
  - <Redirect> enables the **default route** specification
  - <Switch> enables **grouping** together several routes
    - Will iterate over all its children and find the first one that matches the path

### 2.8. Navigation
- Navigation is supported through the <Link> and <NavLink> components(that is provided by the ReactRouter):
  - <Link> creates links in your application
    - Will render as <a> in the HTML
  - <NavLink> also attaches the _active_ class(CSS) to the link when its prop matches the current location

### 2.9. Exercise: React Router
- Integrate react router into our application and then make use of it to navigate to various views in our application
- ```yarn add react-router-dom@4.2.2```
- We use \<Switch\> Component to enclose a couple of \<Route\>s into my main component. 
- One way you can supply a component to \<Route\> is define the function component in line. The other way would be for me to explicitly declare the function component.
  - ```<Route path="/home" component={HomePage} />```
  - 
```
    const HomePage = () => {
        return(
            <Home />
        );
    }
```
  - Also, we can pass props in as a function component
  - ```<Route exact path="/menu" component={() => <Menu dishes={this.state.dishes} />} />```
- And, I will make use of \<Redirect\> to specify a default route.
- ```<Redirect to="/home" />```
- If the route does not match any one of these(either home or menu), then I will redirect to home.
- In HeaderComponent, import Nav, NavbarToggler, Collapse, NavItem(from reactstrap) and NavLink(from react-router-dom)
- When we apply NavLink, it will add an \<a\> tag to that link and also automatically add the _active_ if the URL matches what is being specified in the NavLink there.
- ```expand="md"``` makes Navbar to be shown in its full form only for medium to extra large screen size. (From Bootstrap, you realize that we were able to collapse the Navbar for responsive website layout. We will collapsing the Navbar for extra-small and small screen sizes. If it is "sm", for small to extra large screen sizes the Navbar will be shown in its full form)  
- ```className="mr-auto"``` mr-auto from Bootstrap's course, you realize that this will add a right margin as much as necessary there.  
- 
```

<Collapse isOpen={this.state.isNavOpen} navbar>
    <Nav navbar>
        <NavItem>
            <NavLink className="nav-link" to="/home">
                <span className="fa fa-home fa-lg"></span> home
            </NavLink>
        </NavItem>
        <NavItem>
            <NavLink className="nav-link" to="/aboutus">
                <span className="fa fa-info fa-lg"></span> About Us
            </NavLink>
        </NavItem>
        <NavItem>
            <NavLink className="nav-link" to="/menu">
                <span className="fa fa-list fa-lg"></span> Menu
            </NavLink>
        </NavItem>
        <NavItem>
            <NavLink className="nav-link" to="/contactus">
                <span className="fa fa-address-card fa-lg"></span> Contact Us
            </NavLink>
        </NavItem>
    </Nav>
</Collapse>
```
- Nav, NavItem, NavLink enable us to navigate to the various views of our application.
- className="nav-link" is from Bootstrap which styles the link appropriately to fit it in to the Navbar
- We also apply the \<Collapse\> reactstrap component to the navbar
- And apply \<NavbarToggler\> in order to toggle this Collapse on and off. This adds in a button to the Navbar and this button will be shown only on extra-small to small screen sizes. For medium to extra large screen sizes, this button will be hidden.
- In order to make 'toggleNav()' method available for use within your JSX, you need to 'bind' this in your code.(Earlier, you recall that we used to do that as an arrow function. This is another way of doing it)  
- ```this.toggleNav = this.toggleNav.bind(this);```  
- In the FooterComponent, we changed 
```
<li><a href="#">Home</a></li>
<li><a href="#">About</a></li>
<li><a href="#">Menu</a></li>
<li><a href="contactus.html">Contact</a></li>
```
to
```
<li><Link to="/home">Home</Link></li>
<li><Link to="aboutus">About Us</Link></li>
<li><Link to="menu">Menu</Link></li>
<li><Link to="contactus">Contact Us</Link></li>
```
by using \<Link\> from 'react-router-dom'

## [ 03. Single Page Applications ]

### 3.1 Traditional Web Sites
- If you visit a website, you may be requesting for access to a particular page.
  - Typically, the index.html page is the first one that you fetch when you visit website.
- When the page is downloaded from the server to your browser and then this will be displayed in your browser.(include not just the index.html but also other resources that may be needed to be downloaded in order to construct the index.html page)
- Subsequently, if you navigate to another page in your website(e.g., contactus.html)
  - this will result in your browser sending another request to the server to fetch the second page.
  - So it will initiate an entire request to server and then all the resources needed for constructing the second page will have to be downloaded from the server.
- So, as you move from one page to another page, it will involve every new page to be loaded from the server and **this would involve a roundtrip time** to the server to fetch all the resources required for constructing those pages.
- Now, imagine that your website has many pages, then obviously, every single piece that your web page requires for rendering will require a full roundtrip time to the servers.
- What you would notice often is that many of these pages have a lot in common.(e.g., header, footer and some other piece of information)
- With the use of caching on the browser side, you can mitigate some of these problems by reusing the already fetched resources from your cache, but still every new page that you navigate to will require an entire page to be reloaded from the server side.

### 3.2 Single Page Applications
- In a single-page application, typically, we have developed a web application. 
- So, when the browser navigates to the website, then this will request for the web application to be downloaded from the server side. So this will be , for example, contained in a master page like index.html, which will trigger an entire set of assets that are required for rendering your web app to be downloaded to your client side. And how these assets are packaged depends upon how you design your application and also what framework you use to design your web application.
- But nevertheless, you have **one single large download** at the start of your web application.
- Subsequent changes to the client side, for example, initiated by a click on a link, will initiate a new request to the server side.
- But in this case, very often you're only downloading some data, perhaps in the form of JSON data from the server side.
- So, in this case, each of these may require only access to a server just to download the JSON data, which then may enable you to completely render the new view in your single-page application.
- So, the initial page download, of course, is always there but most subsequent interactions with the server will be simply for downloading data, typically in the form of JSON or XML depending on how you design your data format.
- So, in this circumstances, **you will save a lot of roundtrip time to the server for downloading a lot of assets**. That, indeed, is the significant feature of single-page applications.
- Now, with **pre-rendering of some of the views on the server side itself**, you can even mitigate some of the initial downloading time for your web application.
- Also, single-page applications enables you to deliver a user experience that is more closer to what they see with desktop applications. Once the initial web app is downloaded, thereafter, most other interactions would seem like you are interacting with a desktop application.

### 3.3. What is Single Page Application?
- Web application or web site that fits in a single page
  - No need to reload the entire page
  - UX like a desktop/native application
  - Most resources are retrieved with a single page load
  - Redraw parts of the page when needed without requiring a full server roundtrip
Of course, this doesn't come without its own set of issues that need to be addressed.  

### 3.4. Challenges in SPA
- Search engine optimization
  - They are not optimized for search engines.
  - So, if you have search engines that crawl your website to extract data and index information, then single-page applications may not necessarily be cooperative in this case.
  - But, even search engine optimization with the current day framework have come far down the road.
- Partitioning the responsibility between client and server
  - how much of the web construction should be offloaded to the client side as opposed to the server side?
  - So, the server is pretty much acting as a data source in single-page applications and much of the work is offloaded to the client side.
  - From one perspective, this gives you much more scalable way of delivering your web application to your client side because much of the rendering work is done on the client side. Now you can optimize this to some extent to offset the initial download of the web application from the server side by doing part of the rendering on the server side.
- Maintaining history
  - When you click on a back button or a forward button, where would you take the user to?
  - Do you save enough information that you'll be able to navigate among the different views of your application and so on?
- Analytics
  - How do you support analytics on your web page?
  - How do you collect the analytics data and so on?
- Speeding up the initial page load
  - Speeding up the initial page load is something that is of concern when you are designing a web application.
  - You can mask a little bit of the initial download time for the web application by doing partial rendering from the server side itself

### 3.5. React Router
- Paths specified as a URL
- Paths can also carry parameter values:
  - e.g., /menu/42
  - where 42 is a route parameter
- Route parameters specified in the path specification as a token
  - e.g., path: 'menu/:id'
  - where 'id' becomes a token which gives the route parameter

### 3.6. React Parameters
- Route parameters can be specified using a link parameter while specifying the link
  - e.g., ```<Link to{`/menu/${dish.id}`}>```
  - Note that when we specify something like this we'll have to enclose this in **"back quotes"**
  - **"back quotes"** means whatever is enclosed inside here, so if I put a JavaScript value there that would be evaluated and then replace that value there.
  - The same procedure can be used also in NavLink or wherever you want to pass this information over
- Route passes three props to the component:
  - _**match, location, history**_
  - match: the one that carries the route parameters inside it as its own properties.
  - location: where you are in the URL location
  - history: will allow you to go back
  - We'll look at how the match prop can be used to extract the parameter that is passed in the URL.

### 3.7. match Object
- This match object enables us to determine a path
- match object provides information about how a <Route path> matched the URL
  - params: an object that contains key/value pair parsed from the URL corresponding to the dynamic segments of the path
  - e.g., if path is specified as **/menu/:id**, then a path like **/menu/42** will result in **match.params.id** being equal to **"42"**


### 3.8. Exercise: Single Page Applications Part2
- Breadcrumbs allows me to add some information to the top of the menu page
- ```const DishWithId = () => { ... }```
  - When this is invoked this will get that parameter that is required.
- 
```
<Route exact path="/menu" component={() => <Menu dishes={this.state.dishes} />} />  
<Route path="/menu/:dishId" component={DishWithId} />
```
## Assignment 2: React Router and Single Page Applications
## UI Design and Prototyping
