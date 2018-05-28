### Componente App

`create-react-app` nos generó un componente principal llamado App. Vamos a editar el mismo para definir el layout de nuestra aplicación. 

Editamos el archivo `src/App.js` para que se vea de la siguiente manera:

```jsx
import React, { Component } from 'react';

class App extends Component {
  render() {
    return (
      <div className="App-container">
        <div className="App-header">
          <a className="App-header-logo">
            <span className="App-header-logo-default"></span>
          </a>
        </div>
        <div className="App-content">
        </div>
      </div>
    );
  }
}

export default App;
```

***

### Agregamos estilos CSS

Vamos a ponerle un poco de color a nuestra aplicación agregando código CSS propio. Debemos reemplazar el código del archivo `src/index.css` con los estilos de nuestra aplicación. Los pueden encontrar [aquí](https://gist.github.com/acostami/e7aa33d3e50d957d2dea4640c1ddb58e).

Si todo funciona según lo esperado, visitando nuevamente `http://localhost:3000` deberíamos poder ver lo siguiente: 

![wye-trello-layout](https://i.imgur.com/MzJz25a.png)

### Commit en git

```bash
git add -A
git commit -m "Layout principal"
```

***

[Siguiente: 3.a Listado de boards](https://github.com/wyeworks/react-workshop-2018/wiki/03.a-Listado-de-boards)