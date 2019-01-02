## 1. React Component Types

#### 1.1 Component Types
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

#### 1.2. Presentational Components
- Mainly concerned with rendering the **"view"**
  - How things look(markup, styles)
- Render the view based on the data that is passed to them in props
- **Do not maintain their own local state**
  - Can be relaxed to maintain **only UI state** than data

#### 1.3. Container Components
- Responsible for making things work
  - Data fetching, state updates
- Make use of presentational components for rendering 
  - Can wrap presentational components in wrapping divs
- Provide the data to the presentational components
- Maintain state and communicate with data sources

#### 1.4. React Component Lifecycle
- React Component goes through the following lifecycle stages:
  - Mounting
  - Updating
  - Unmounting
- Several lifecycle methods available in each stage

#### 1.5. Updating Lifecycle Methods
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

#### 1.6. Class Components
- Extend React.Component to get class components
- Need to implement the render() method that returns the view
- Can have local state
- Lifecycle hooks
- But if your component is very **simple** and doesn't require this much of elaborate implementation, there's a much simpler way of implementing React Components. It's called as **Functional Components.**

#### 1.7. Functional Components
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
#### 2.1. Virtual DOM
- Browser DOM is a browser object
  - When you render something in your web page, the Browser DOM is built up, and so any changes that you want to make to your web page will be effected when you make changes to the Browser DOM.
- Virtual DOM is a React object
  - A lightweight representation of the Browser DOM
  - In-memory tree data structure of plain JS objects
    - Manipulations extremely fast compared to modifying the browser DOM
    - When you change anything in the Browser DOM, you need to go and re-render the web page allover again
    - Any changes are reflected at the Virtual DOM first. And then, after that, we will see how the Browser DOM gets manipulated.
  - Created completely from scratch on every setState

#### 2.2. Virtual DOM Diffing and Re-rendering
- Not all components make it affected by changes to the state of your application.


<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/Virtual_DOM_Diffing_and_Re-rendering.png" width="500">


- Three components are marked with red color are the ones that have been affected by a change in the state for my React application.
- That means, you will have to re-render your view in the browser
- That means, you will need to manipulate the Browser DOM
- The React application will compare the differences between the previous version of the DOM and the current modified version of the DOM. To notice which parts of the Virtual DOM tree have changed, then you know which of the components need to be re-rendered.
- These three red components are effected due to the change in the state, then it may result in re-rendering of all those nodes that are marked in purple to the right of this picture. So, only that part of the DOM tree may have to be re-rendered.

#### 2.3. Updating the DOM
- Diffing algorithm will detect those nodes that are changed
  - Updates the entire sub-tree if diffing detects that two elements are of different types
  - Using "key" you can hint child elements as stable
    - No need to re-render where keys do not change
    - In case of rendering multiple items, for example, in a list, you can use the key attribute in the list items in order to indicate which child elements are stable.
    - Indeed, that is the reason when we rendered list, we always supply the key attribute to each list item.
  - React Fiber: new reconciliation algorithm in React 16
    - Incremental rendering
    - It is a lot more faster in performing the diffing and identifying what needs to be changed in the Browser DOM to update the views.

#### 2.4. Exercise: Header and Footer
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


## Single Page Application
## Assignment 2: React Router and Single Page Applications
## UI Design and Prototyping
