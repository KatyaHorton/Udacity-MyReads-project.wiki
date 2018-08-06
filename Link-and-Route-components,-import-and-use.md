## Link component

1. Install ```Link``` component in both ```BooksSerach``` and ```BooksShelf``` components:

```Javascript
import { Link } from 'react-router-dom' 
```

2. Create Link in the render() method in 

- ```BooksSearch``` component:

```Javascript
<Link
  to='/'
  className="close-search">
   Close
</Link>
```

- ```BooksShelf``` component:

```Javascript
<Link
 to='/search'
  className="open-search">
   Open
</Link>
```

## Route component 

1. imports Route component to ```App``` component:

```Javascript
import { Route } from 'react-router-dom'
```

2. Display either ```BooksShelf``` or ```BooksSearch``` component depending on the path: 

```Javascript
      <div className="app">
        <Route exact path='/'
			render={() =>
			(<BooksShelf />	
		)}/>
		 
		<Route path='/search'
			render={() =>
			(<BooksSearch />	
		)}/>
      </div>
```
