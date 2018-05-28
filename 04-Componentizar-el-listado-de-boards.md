En el paso anterior creamos un componente para mostrar todos los boards. En este paso vamos a extraer a un componente cada uno de ellos.

Comenzemos por ver como está conformada nuestra aplicación actualmente:

![listado de boards](https://i.imgur.com/OV6aXN8.png)

Se puede ver como cada board es simplemente un `<li>` en nuestro HTML. En este paso, nos dedicaremos a crear un nuevo componente que englobe a cada board. Al final del paso se adjunta una imágen con el resultado final.

## Creamos el componente BoardTile

Creamos el archivo `src/components/BoardTile.js`, cuyo contenido debería ser:

```jsx
import React, { Component } from 'react';

class BoardTile extends Component {
  render() {
    return (
      <li className="BoardTile">
        <a className="BoardTile-link">
          <span className="BoardTile-fade"></span>
          <span className="BoardTile-details">
            <span className="BoardTile-details-name">
              {this.props.name}
            </span>
          </span>
        </a>
      </li>
    );
  }
}

export default BoardTile;
```

## Invocamos el componente BoardTile desde nuestro componente `Boards.js`

Editamos el archivo `src/components/Boards.js` importando el nuevo componente, para ello agregamos la siguiente línea: 

```diff
  import React, { Component } from 'react';
+ import BoardTile from './BoardTile';
```

Y luego, lo invocamos, pasándole el nombre de cada board en particular:

```jsx
<ul className="Boards-list-container">
  {
    this.state.boards.map((board) => {
       // ######## Agregar: COMIENZO bloque
       return <BoardTile name={board.name} id={board.id} key={board.id} />
       // ######## Agregar: FIN bloque

       // ######## Quitar: COMIENZO bloque
       return (
         <li className="BoardTile" key={board.id}>
           <a className="BoardTile-link">
             <span className="BoardTile-fade"></span>
             <span className="BoardTile-details">
               <span className="BoardTile-details-name">
                 {board.name}
               </span>
             </span>
           </a>
         </li>
       )
       // ######## Quitar: FIN bloque

    })
  }
  <li className="NewBoardLink">
    <a className="NewBoardLink-link">
      Create new board…
    </a>
  </li>
</ul>
```

## Invocamos el futuro componente NewBoardLink

Editamos el archivo `src/components/Boards.js`, invocando el componente que nos permitirá ir al formulario de creación de boards. Para esto, primero debemos importar el componente:

```diff
  import React, { Component } from 'react';
  import BoardTile from './BoardTile';
+ import NewBoardLink from './NewBoardLink';
```

Y luego, lo invocamos:

```diff
<ul className="Boards-list-container">
  {
    this.state.boards.map((board) => {
      return <BoardTile name={board.name} id={board.id} key={board.id} />
    })
  }
+  <NewBoardLink/>
-  <li className="NewBoardLink">
-    <a className="NewBoardLink-link">
-      Create new board…
-    </a>
-  </li>
</ul>
```

## Agregamos el componente NewBoardLink

Finalmente, creamos el archivo `src/components/NewBoardLink.js`, cuyo contenido debería ser el siguiente:

```jsx
import React, { Component } from 'react';

class NewBoardLink extends Component {
  render() {
    return (
      <li className="NewBoardLink">
        <a className="NewBoardLink-link">
          Create new board…
        </a>
      </li>
    );
  }
}

export default NewBoardLink;
```

Probamos en el browser:

![wye-trello-boards-api](https://i.imgur.com/0y9pZRJ.png)

***

### Commit en git

```bash
git add -A
git commit -m "Componentizar el listado de boards"
```

***

[Siguiente: 5. Navegación](https://github.com/wyeworks/react-workshop-2018/wiki/05.-Navegaci%C3%B3n)