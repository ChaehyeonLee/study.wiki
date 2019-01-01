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

## React Router
## Single Page Application
## Assignment 2: React Router and Single Page Applications
## UI Design and Prototyping
