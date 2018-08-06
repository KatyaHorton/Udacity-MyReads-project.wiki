## Installing ReactRouter:

1. Install **ReactRouter**

```Javascript
npm install --save react-router-dom
```

2. Import the component to ***index.js***

```Javascript
 import { BrowserRouter } from 'react-router-dom'
```

3. Wrap entire App in the BrowserRouter in **index.js** file:

```Javascript
ReactDOM.render(
 <BrowserRouter><App /></BrowserRouter>, 
 document.getElementById('root') 
)
```

