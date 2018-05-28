## Invocamos el futuro componente CardTile

Editamos el archivo `src/components/ListTile.js`, invocando el futuro componente. Para esto, primero debemos importar el componente:

```diff
  import React, { Component } from 'react';
+ import CardTile from './CardTile';
```

Y luego, lo invocamos, pasándole el contenido de cada card en particular:

```diff
{
   this.state.cards.map((card) => {
+    return <CardTile key={card.id} text={card.text} />
-    return (
-      <div className="CardTile" key={card.id}>
-        <div className="CardTile-details">
-          <span className="CardTile-title">{card.text}</span>
-        </div>
-      </div>
-    )
  })
}
```

## Agregamos el componente CardTile

Creamos el archivo `src/components/CardTile.js`, cuyo contenido debería ser el siguiente:

```jsx
import React, { Component } from 'react';

class CardTile extends Component {
  render() {
    return (
      <div className="CardTile">
        <div className="CardTile-details">
          <span className="CardTile-title">{this.props.text}</span>
        </div>
      </div>
    );
  }
}

export default CardTile;
```

Probamos en el browser:

![wye-trello-board-list-cards](https://i.imgur.com/ihFZ6Fc.png)

***

### Commit en git

```bash
git add -A
git commit -m "Componentizar las tarjetas"
```

***

[Siguiente: 9. Creación de listas](https://github.com/wyeworks/react-workshop-2018/wiki/9.0-Creaci%C3%B3n-de-listas)