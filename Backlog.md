# Backlog


SPRINT 1:  (28-04-2021 // 04-05-2021)
  1. BBDD: Crear base de datos.
  2. APP: Crear pantalla LOGIN para usuarios solo visual.
  3. DESKTOP: Crear pantalla LOGIN para restaurantes solo visual.
  4. API/APP: Crear endpoints necesarios para el login de usuarios, controlando el hash de la contraseña.
  5. API/DESKTOP: Crear endpoints necesarios para el login de restaurantes, controlando el hash de la contraseña.
  6. API: Subir la API en producción a Heroku, para poder hacer las llamadas desde la APP.
  7. APP: Crear pantalla de registro para usuarios solo visual, pidiendo los campos básicos (Nombre, apellidos, dni, telefono...).
  8. API/DESKTOP: Crear pantalla de registro para restaurantes solo visual, pidiendo todos los campos menos codigo (Dado automaticamente por la aplicación).
  9. API/APP: Crear endpoints necesarios para el registro de usuarios, teniendo en cuenta el hash de la contraseña.
  10. API/DESKTOP: Crear endpoints necesarios para el registro de restaurantes, teniendo en cuenta el hash de la contraseña.
  11. APP+API: Implementar LOGIN y REGISTRO de usuarios contra la API.
  12. DESKTOP+API: Implementar LOGIN y REGISTRO de restaurantes contra la API.
  13. APP: Pantalla inicial con 2 navTabs: Inicio y Perfil.
  14. APP/Inicio: Agregar un boton y un input para buscar por codigo un restaurante.
  15. API: Endpoints necesarios para buscar por codigo un restaurante.
  16. APP/Inicio: Al pulsar el botón buscar restaurante, se llama a la API y si se encuentra, mostrarlo en una lista
  17. DESKTOP: LOGIN comprueba datos locales y si es correcto da acceso al menú principal de la aplicacion.
  18. DESKTOP: Navegar entre ventanas correctamente, si cierran la aplicación vuelve al launcher/pantalla de login.
  19. API: Documentar los ENDPOINTS en el repositorio correspondiente.

SPRINT 2:  (05-05-2021 // 11-05-2021)

  21. APP: Acordeón que muestra el resultado de la busqueda de restaurante por codigo, el cual muestra su información mas relevante.
  22. DESKTOP: Crear función que llame a la API y obtenga la respuesta de la llamada.
  23. DESKTOP/API: Implementar Login mediante la API que compruebe los datos del restaurante para darle acceso.
  24. DESKTOP: Generar el objeto interno a partir de la respuesta de la llamada.
  25. APP: Al clickar el botón "Ver carta" al final de la información de restaurante, se abre un popup animado.
  26. APP: El popup contiene: Nombre del restaurante, lista con acordeon de platos (no es necesario visualizar todo) y boton (x) para cerrar.
  27. API: Endpoint para obtener todos los ingredientes.
  28. API: Endpoint para recuperar todos los alergenos.
  29. API: Endpoint para obtener alergenos a partir de una lista de ID's.
  30. API/DESKTOP: Al hacer login, crear todos los ingredientes y alergenos que hay en la base de datos.
  31. APP: Al lado del nombre del restaurante, hay un simbolo para guardar en favoritos ese restaurante (o quitarlo)(solo mockup).
  32. API: Endpoint para recuperar los ingredientes.
  33. API: Endpoint para recuperar los restaurantes favoritos del usuario.
  34. APP: El apartado de restaurantes favoritos debe mostrar la información detallada de todos los restaurantes.
  35. APP: Mostrar lista de ingredientes dentro de su respectivo plato.

SPRINT 3:  (12-05-2021 // 19-05-2021)

  36. APP: Implementar funcionalidad al favorito del usuario.
  37. DESKTOP: Al hacer LOGIN, crear los platos del restaurante y asignarle sus respectivos ingredientes.
  38. DESKTOP: Crear ventana post-login con 3 botones: Gestionar platos, Consultar ingredientes y Perfil
  39. API: Definir, documentar e implementar CUD de platos.
  40. DESKTOP/Gestionar Platos: La ventana contiene una lista de platos del restaurante. Al seleccionar un plato, se puede clickar a "Editar" o "Eliminar". También contiene un botón de "Crear plato".
  41. APP/Perfil: Se muestran todos los datos del usuario y 2 botones: Modificar contraseña y Gestionar alergias (Abrir popup en ambos casos).
  42. APP: Comparar correctamente ingredientes y alergenos e identificar si hay alergia o no.
  43. APP: Mostrar la spec anterior visualmente en la lista de platos.
  44. DESKTOP/Consultar ingredientes: Ventana con una lista para ver todos los ingredientes y su correspondiente alergeno, con botón de "Atrás".
  45. DESKTOP/Perfil: Se muestran todos los datos del restaurante y 2 campos de texto modificables: Telefono y dirección. Al final del todo añadir un botón guardar, y otro para volver a la pantalla principal.
  46. DESKTOP/Gestionar Platos/Crear: Formulario para crear un plato con lista de ingredientes añadidos y lista de todos los ingredientes, campo de texto para el nombre y botón de guardar.
  47. DESKTOP/Gestionar Platos/Editar: Abrir ventana sin cerrar la anterior que muestra toda la información del plato, una lista de ingredientes del plato y una lista de todos los ingredientes para añadir. Finalmente un botón de guardar.
  48. DESKTOP/Gestionar Platos/Eliminar: Añadir funcionalidad con dialogo de confirmación para eliminar el plato previamente seleccionado.
