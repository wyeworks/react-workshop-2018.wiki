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
      return <BoardTile key={board.id} id={board.id} name={board.name} />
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

Probamos en el browser:

![wye-trello-boards-api](https://i.imgur.com/g8IY4B5.png)

Observación: Notar como nuestro `<li>` que mencionábamos al comienzo de este paso se "convirtió" en nuestro nuevo componente `BoardTile`
***

### Commit en git

```bash
git add -A
git commit -m "Agregamos el componente BoardTile"
```

***

[Siguiente: 5. Navegación](https://github.com/wyeworks/react-workshop-2018/wiki/05-Navegaci%C3%B3n)

```bash
# Agregar el remote si no se hizo antes
git remote add origin https://github.com/wyeworks/react-workshop-2018.git
git fetch origin
# Fin paso opcional

git reset --hard 7898b8f
```