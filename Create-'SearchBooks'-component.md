1. Create ***BooksShelf*** component, export/import it:

```Javascript
import React from 'react'
import './App.css'

class BooksShelf extends React.Component {
  state = {
...
  }

  render() {
    return (
      <div>BooksShelf</div>
    )}}

export default BooksShelf

```

2. Create ***BooksSearch*** component, export/import it:

```Javascript
import React from 'react'
import './App.css'

class BooksSearch extends React.Component {
  state = {
...
  }

  render() {
    return (
      <div>BooksSearch</div>
    )}}

export default BooksSearch

```


3. Import ```BooksSearch``` and ```BooksShelf``` components to ```BooksApp``` component 


```Javascript
import BooksSearch from './BooksSearch'
import BooksShelf from './BooksShelf'
```