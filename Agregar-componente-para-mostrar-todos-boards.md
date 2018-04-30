Tenemos el componente principal de nuestra aplicación, ahora vamos a agregar un componente para mostrar todos los boards del usuario.

## Agregamos el componente para los boards

Agregamos una carpeta `components` dentro de la carpeta `src` y luego agregamos el archivo `src/components/Boards.js` y lo editamos agregando algo de contenido.

```jsx
import React, { Component } from 'react';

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
            <li className="BoardTile">
              <a className="BoardTile-link">
                <span className="BoardTile-fade"></span>
                <span className="BoardTile-details">
                  <span className="BoardTile-details-name">
                    Board 1
                  </span>
                </span>
              </a>
            </li>
            <li className="BoardTile">
              <a className="BoardTile-link">
                <span className="BoardTile-fade"></span>
                <span className="BoardTile-details">
                  <span className="BoardTile-details-name">
                    Board 2
                  </span>
                </span>
              </a>
            </li>
            <li className="NewBoardLink">
              <a className="NewBoardLink-link">
                Create new board…
              </a>
            </li>
          </ul>
        </div>
      </div>
    );
  }
}

export default Boards;
```

## Invocamos el componente Boards

Tenemos el nuevo componente Boards, ahora lo invocamos desde el componente principal `WyeTrello`.

Abrimos el archivo del componente `src/WyeTrello.js` y lo editamos primero importando el componente.

```diff
   import React, { Component } from 'react';
+  import Boards from './components/Boards';
```

Luego agregamos la invocación al componente.

```diff
render() {
  return (
    <div className="WyeTrello-container">
      <div className="WyeTrello-header">
        <a className="WyeTrello-header-logo" to="/">
          <span className="WyeTrello-header-logo-default"></span>
        </a>
      </div>

      <div className="WyeTrello-content">
+        <Boards/>
      </div>
    </div>
  );
}
```

Probamos en el browser:



Siguiente paso: [Agregar componente para mostrar el preview de un board]()

***

#### Check Point

Si se necesita "ponerse al día" con los pasos hasta este punto ejecutar los siguientes comandos:

```bash
# Agregar el remote si no se hizo antes
git remote add origin https://github.com/wyeworks/react-workshop-2018.git
git fetch origin

git reset --hard SHA
```