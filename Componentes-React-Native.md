### Imagenes:
`<Image source={require('./assets/logo.png')}
                      style={{width:300, height:70}}/>`

### ScrollView
`scrollView: {
    /* scrollView es la vista que se queda cuando haces scroll, hacia arriba o hacia abajo, más de lo que hay de contenido*/
    backgroundColor: Colors.lighter,
  }`

### Platform:
Permite aplicar estilos distintos a la App en función del SO en el que se ejecute.
Hay que importar 'Platform' en 'React-native'.
Por ejemplo para tener un color distinto en el cuerpo de la App:
`backgroundColor: Platform.select({
      ios: 'blue',
      android: 'green'
    })`