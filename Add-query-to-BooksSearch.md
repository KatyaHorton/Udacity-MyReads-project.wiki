1. Add ```query``` property to our string

```Javascript
state = {
 query=''
}
```


2. Update input field
- value always has to be 'this.state.query'
- when input field changes we want to update our query (create updateQuery function)

```Javascript
<input 
 type="text" 
 placeholder="Search by title or author"
 value={this.state.query}
 onChange={(event) => this.updateQuery(event.target.value)}
 />			
```

3. Add function to update query when input field is a target of change:
- updates query with setState() 
```Javascript

updateQuery = (query) => {
this.setState({ query: query.trim() })
}
```

4. To check if query is actually getting updated when smth is typed in the ```input``` use that code: 

```Javascript
{JSON.stringify(this.state.query)}
``` 

5. Install packages to update ```state``` to filter books:

```
npm install --save escape-string-regexp sort-by
```

- restart application
- import packages 

```Javascript
 import escapeRegExp from 'escape-string-regexp' 
 import sortBy from 'sort-by'
```

6. Create new variable which will display only books with fit the filter based on the state of query:
```Javascript
  let showBooks
  	if (this.state.query) {
		const match = new RegExp(escapeRegExp(this.state.query), 'i')
		showBooks = this.props.books.filter(
//search must match either book author or title
		(book) => match.test(book.title)
//if it does not match any of them, showBooks should be an empty string         									)
		} else {
			showBooks = []
		} 
```