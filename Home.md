¡Bienvenido al wiki del workshop de React + Ruby on Rails API!

En este workshop vamos a construir una aplicación sencilla basada en la aplicación Trello. La idea es que esa aplicación permita gestionar Boards, Listas y Tarjetas.

## Requisitos

- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- Editor de código con soporte para Ruby/HTML/CSS/JS (puede ser [Sublime](https://www.sublimetext.com/) o [Atom](https://atom.io/)).

Tenemos una máquina virtual donde ya están preinstaladas todas las herramientas necesarias para poder realizar el workshop. 

Esta máquina contiene ~~Ubuntu 16.04 LTE~~ y todas las herramientas necesarias para trabajar en el workshop.

Para iniciar esta máquina virtual simplemente hay que darle *Start* desde VirtualBox.
Una vez que Ubuntu haya booteado se corre el siguiente comando desde la terminal que nos indicará la versión de Rails instalada (5.1.1):

```bash
rails --version
```

## Lista de pasos del workshop

### Día 1

1.  [Setup del proyecto](https://github.com/wyeworks/react-workshop-2018/wiki/1.-Setup-del-Proyecto)
2.  Crear el componente principal                                                    [WyeTrello]
3.  Agregar estilos CSS
4.  [Crear componente BoardsIndex](https://github.com/wyeworks/react-workshop-2018/wiki/4.-Agregar-componente-para-mostrar-todos-boards) (integrado con la api)                              [Boards]
5.  [Crear componente BoardTile](https://github.com/wyeworks/react-workshop-2018/wiki/5.-Agregar-componente-para-mostrar-el-preview-de-un-board)                                                       [BoardTile]
6.  [Crear componente CreateNewBoard](https://github.com/wyeworks/react-workshop-2018/wiki/6.-Agregar-componente-para-enlazar-al-usuario-a-la-creaci%C3%B3n-de-un-board)                                                  [NewBoardLink]
7.  [Agregar router](https://github.com/wyeworks/react-workshop-2018/wiki/7.-Agregamos-react-router)
8.  Crear componente BoardShow (integrado con la api, pero sin componentes internos) [Board]
9.  Crear componente List                                                            [ListTile]   
10. Crear componente Card                                                            [CardTile]
11. Crear componente AddList                                                         [NewListLink]
12. Crear componente AddBoard                                                        [NewBoard]    
13. Agregar tests a un componente

### Día 2

1. Crear una API para el backend con [Rails API](http://guides.rubyonrails.org/v5.0/api_app.html)
2. Hacer el CRUD de Boards y remplazar el endpoint de la API en la app de React
3. Hacer el CRUD de Lists y remplazar el endpoint de la API en la app de React
4. Hacer el CRUD de Cards y remplazar el endpoint de la API en la app de React

