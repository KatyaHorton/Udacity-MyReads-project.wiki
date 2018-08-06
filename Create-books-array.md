1. Create books array in state of ```App.js```:

```Javascript
  state = { 
 	books: []
  }
```

2. Add props to ```BooksShelf``` and ```BooksSearch``` to access ```this.state.books``` from these components: 

```Javascript
  books={this.state.books}
```

3. Add ```componentDidMount()``` method: 

```Javascript
componentDidMount(){
		BooksAPI.getAll().then((books) => {
		this.setState({ books: books})
	})}	
```

This function is going to invoked by react whenever that component is mounted to the view, calling BooksAPI.getAll() will return us a promise.  	