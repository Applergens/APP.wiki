## Manual de usuario
Al iniciar la aplicación nos encontramos con un LOGIN/REGISTRO de usuario
* Para registrarse:
   - Clic al botón "Regístrate".
   - Llenamos todos los campos correctamente.
   - Clic al botón de "Registrarse".
* Para iniciar sesión:
   - Llenamos los campos email y contraseña
   - Clic en "Entrar"
Para ambos casos se nos abrirá un menú con dos opciones:
* INICIO:
  - Buscador para encontrar un restaurante por su código (Siempre mayor a 100000, dado por el restaurante).
  - Apartado para restaurantes favoritos.
  - Al buscar un restaurante y desplegar su información pulsando encima, el botón "Ver Carta" abrirá una ventana con todos los platos del restaurante:
    > Al lado del nombre del plato aparecerá un "tick" o una cruz según si puedes consumir ese plato o no dependiendo de tus alergias.
    > Al lado del nombre del restaurante aparece una estrella, la cual si esta amarilla significa que ese restaurante lo tienes en favoritos. Al pulsar en ella, se añade o elimina de tus favoritos.
* PERFIL:
  - Vemos la información del usuario, con 2 botones para editar información:
    > Cambiar contraseña: Abre una ventana para cambiar la contraseña mediante la contraseña antigua y una nueva.
    > Cambiar alergias: Abre una ventana con todos los alérgenos, dejando ver seleccionados los que ya hay marcados por el usuario.

## Tecnologías implementadas
* JavaScript: Código ejecutable de la aplicación.
* Node.js
* Cordova.js
* HTML5: Para la parte visual de la aplicación.
* CSS: Para los estilos de HTML5.
* AJAX: Conexión al servidor de la aplicación.
* jQuery