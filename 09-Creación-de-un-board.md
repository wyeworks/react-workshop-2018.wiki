## Agregamos el componente NewBoard

Creamos el archivo `src/components/NewBoard.js`, cuyo contenido debería ser el siguiente:

```jsx
import React, { Component } from 'react';

class NewBoard extends Component {
  render () {
    return (
      <div className="NewBoard-overlay">
        <div className="NewBoard-box">
          <form>
            <div className="NewBoard-tile">
              <button type="button" className="NewBoard-close-button">
                <span className="icon-sm icon-close"></span>
              </button>
              <div>
                <input placeholder="Add board title" className="NewBoard-tile-input"/>
              </div>
            </div>
            <button className="NewBoard-tile-btn" type="">Create Board</button>
          </form>
        </div>
      </div>
    );
  }
}

export default NewBoard;
```


Luego, agregamos un `<Link>` a la nueva ruta en el `src/components/Boards.js`:


```diff
  import React, { Component } from 'react';
  import BoardTile from './BoardTile';
+ import { Link } from 'react-router-dom';

  ...

  class Boards extends Component {
    render() {
      return (
        <div className="Boards">
          <div className="Boards-container">
            <div className="Boards-header">
              <div className="Boards-header-icon">
                <span className="Boards-header-icon-member"></span>
              </div>
              <h3 className="Boards-header-name">Personal Boards</h3>
            </div>

            <ul className="Boards-list-container">
              {
                this.state.boards.map((board) => {
                  return <BoardTile key={board.id} id={board.id} name={board.name} />
                })
              }
              <li className="NewBoardLink">
-               <a className="NewBoardLink-link">
+               <Link className="NewBoardLink-link" to='/boards/new'>
                  Create new board…
-               </a>
+               </Link>
              </li>
            </ul>
          </div>
        </div>
      );
    }
    
    ...
```

## Invocamos el componente NewBoard desde `App.js`:

Editamos el archivo `src/App.js`, importando e invocando el futuro componente. Para ello, definiremos una nueva ruta, en la cual renderizaremos el formulario de creación del board:

```diff
  import React, { Component } from 'react';
  import Boards from './components/Boards';
  import Board from './components/Board';
+ import NewBoard from './components/NewBoard';
- import { BrowserRouter, Route, Link } from 'react-router-dom';
+ import { BrowserRouter, Route, Link, Switch } from 'react-router-dom';

  class App extends Component {
    render() {
      return (
        <BrowserRouter>
          <div className="App-container">
            <div className="App-header">
              <Link className="App-header-logo" to='/'>
                <span className="App-header-logo-default"></span>
              </Link>
            </div>
            <div className="App-content">
+             <Switch>
                <Route exact path='/' component={Boards}/>
+               <Route path='/boards/new' component={NewBoard}/>
                <Route path='/boards/:boardId' component={Board}/>
+             </Switch>
            </div>
          </div>
        </BrowserRouter>
      );
    } 
  }

  export default App;
```


Probamos en el browser:

![board-creation](https://i.imgur.com/aQBOd1X.png)

## Creamos un nuevo board

Actualizamos el componente `src/components/NewBoard.js` para crear un nuevo board en el servidor:

```jsx
import React, { Component } from 'react';

class NewBoard extends Component {
  // ###### Agregar: COMIENZO bloque
  constructor(props) {
    super(props);
  
    this.state = {
      title: ''
    };
  }

  titleChange = (e) => {
    this.setState({
      title: e.target.value
    });
  }

  handleSubmit = (e) => {
    e.preventDefault();

    fetch('/boards', {
      method: 'POST',
      headers: {
        'Accept': 'application/json',
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        board: {
          name: this.state.title
        }
      }),
    }).then(res => res.json()).then((board) => {
      this.props.history.push(`/boards/${board.id}`);
    });
  }  
  // ###### Agregar: FIN bloque

  ...
  
  render() {
    ...
  }
```

Ahora actualizamos el render:

```diff
  ...
  render () {
    return (
      <div className="NewBoard-overlay">
        <div className="NewBoard-box">
-          <form>
+          <form onSubmit={this.handleSubmit}>
            <div className="NewBoard-tile">
              <button type="button" className="NewBoard-close-button">
                <span className="icon-sm icon-close"></span>
              </button>
              <div>
-                <input placeholder="Add board title" className="NewBoard-tile-input"/>
+                <input placeholder="Add board title" className="NewBoard-tile-input" value={this.state.title} onChange={this.titleChange} />
              </div>
            </div>
            <button className="NewBoard-tile-btn" type="">Create Board</button>
          </form>
        </div>
      </div>
    );
  }
}

export default NewBoard;
```

## Cerrar el formulario

Agregaremos un enlace para permitir cerrar el formulario de creación de boards, y así poder volver al listado principal. Para ello, modificamos `src/components/NewBoard.js` para importar el módulo `Link`:

```diff
  import React, { Component } from 'react';
+ import { Link } from 'react-router-dom'
```

Y luego, renderizamos dichos enlace:

```diff
 render () {
    return (
      <div className="NewBoard-overlay">
        <div className="NewBoard-box">
          <form onSubmit={this.handleSubmit}>
            <div className="NewBoard-tile">
+             <Link to='/'>
                <button type="button" className="NewBoard-close-button">
                  <span className="icon-sm icon-close"></span>
                </button>
+             </Link>
              <div>
                <input placeholder="Add board title" value={this.state.title}  onChange={this.titleChange} className="NewBoard-tile-input"/>
              </div>
            </div>
            <button className="NewBoard-tile-btn" type="">Create Board</button>
          </form>
        </div>
      </div>
    );
  }
```

## Formulario por encima del listado de boards

Como último detalle visual, haremos que nuestro formulario aparezca por encima del listado de boards inicial.
Para ello, modificaremos nuestras rutas en el archivo `src/App.js` de la siguiente manera:

```diff
  render() {
    return (
      <BrowserRouter>
        <div className="App-container">
          <div className="App-header">
            <Link className="App-header-logo" to='/'>
              <span className="App-header-logo-default"></span>
            </Link>
          </div>
          <div className="App-content">
            <Switch>
              <Route exact path='/' component={Boards}/>
-             <Route path='/boards/new' component={NewBoard}/>
+             <Route path='/boards/new' component={Boards}/>
              <Route path='/boards/:boardId' component={Board}/>
            </Switch>
+           <Route path='/boards/new' component={NewBoard}/>
          </div>
        </div>
      </BrowserRouter>
    );
  }
```

Probamos en el browser:

![board-creation-overlay](https://i.imgur.com/V1Yx7Rj.png)

***

### Commit en git

```bash
git add -A
git commit -m "Creacion de un board"
```

***

[Siguiente: 10. Agregar tests](https://github.com/wyeworks/react-workshop-2018/wiki/10-Agregar-tests)

```bash
# Agregar el remote si no se hizo antes
git remote add origin https://github.com/wyeworks/react-workshop-2018.git
git fetch origin
# Fin paso opcional

git reset --hard 96b173a
```