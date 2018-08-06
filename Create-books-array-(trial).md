1. Import ```BooksAPI```: 

```
import * as BooksAPI from './BooksAPI'
```


2. Create books array in state of ```App.js```:

```Javascript
  state = { 
 	books: []
  }
```

3. Add props to ```BooksShelf``` and ```BooksSearch``` to access ```this.state.books``` from these components: 

```Javascript
  books={this.state.books}
```

4. Add ```componentDidMount()``` method: 

```Javascript
componentDidMount(){
		BooksAPI.getAll().then((books) => {
		this.setState({ books: books})
	})}	
```

This function is going to invoked by react whenever that component is mounted to the view, calling BooksAPI.getAll() will return us a promise.  	

--------------------------
5. From  fetch ```books``` from ```BooksShelf```: 

```Javascript
	<li>
		<div className="book">
         	<div className="book-top">
				<div className="book-cover" style={{ width: 128, height: 193, backgroundImage: `url(${book.imageLinks.smallThumbnail})` }}></div>
			</div>
		</div>
	</li>
```


### NOTE! 

For some reason, it brings the mistake to the file, though the code seems to work OK
