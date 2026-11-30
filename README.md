# cinema-mvnJavaFX 

Aplicación de JavaFX para simular la arquitectura de datos y diseño para un cine.


# Lumina Cines
# Qué hace la aplicación?

Lumina Cines es una aplicación de escritorio en JavaFX para un cine ficticio. Parte de mi análisis UML del caso Cinemex (casos de uso, clases, actividades, secuencia y el esquema de la base). Esa versión del prototipo se centraba en la cartelera, las funciones y la compra de boletos, con el catálogo cargado directo en SQL. Aquí lo armamos como programa de escritorio, con interfaz en español y MySQL como fuente de verdad: todo lo que se consulta o se da de alta queda registrado en la base.

La app abre en la cartelera, sin pedir cuenta. Se pueden ver las películas, entrar a la ficha (sinopsis, duración, clasificación, tráiler) y comprar boletos eligiendo cine, fecha y horario. El mapa de asientos marca si un lugar está disponible, vendido o en proceso; al continuar, los asientos se bloquean unos minutos para que nadie más los tome, y se liberan si el pago falla o se acaba el tiempo. El pago es simulado (se aprueba o se rechaza) y, si sale bien, se emiten boletos digitales con código QR. En una misma compra se puede mezclar tipo de boleto: adulto, menor o tercera edad. También se puede entrar como invitado, dejando solo un correo, o con una cuenta registrada; en Mi cuenta se ven las compras, los puntos y los cines favoritos.

Además de eso hay una sección de Promociones, una Dulcería (se arma el carrito, se paga y se obtiene un QR con folio de recolección) y, solo si se inicia sesión como administrador, un área de Administración. Desde ahí se importan o editan películas y funciones, se arma el carrusel de la portada, se gestionan productos y pedidos de dulcería, y se consulta un reporte de ventas.

Respecto a los diagramas originales, el núcleo se mantiene: consultar cartelera, ver detalles, seleccionar asientos, pagar de forma simulada y distinguir entre invitado y usuario registrado. Lo que se agregó, o se decidió incluir aunque en esa versión del análisis quedaba fuera, es lo siguiente:

- Un panel de Administración. En el documento original las películas, salas y horarios se iban a cargar directo en la base, sin una interfaz de gestión. Aquí el admin puede dar de alta películas y funciones, editar el carrusel, administrar la dulcería y ver un reporte de ventas (boletos, ingresos y desglose por película, función y tipo de boleto). Si una película no tiene ventas se elimina por completo; si ya hay compras, se oculta para no perder el historial.
- Varias fuentes para importar películas (la API del curso, TMDB, iTunes y un catálogo offline), con un desplegable en Administración. Las llamadas a la API corren en segundo plano para que la interfaz no se congele.
- Dulcería completa. En los casos de uso ya aparecía “Agregar dulcería”, pero en esa versión del prototipo se había dejado fuera para concentrarse en las funciones y los asientos.
- Página de Promociones y un carrusel en la portada que el administrador puede armar.
- Vista de Horarios y Cines organizada por fecha; desde ahí se puede hacer clic en la película para pasar a la compra, con el cine y el día ya elegidos.
- Modo claro y modo oscuro.
- Si un invitado vuelve a comprar con el mismo correo, las compras se agrupan. Si ese correo ya pertenece a una cuenta registrada, quedan ligadas a esa cuenta.

No incluimos pasarela bancaria real ni suscripciones tipo Loop, que en el análisis también quedaban fuera de esa versión.

Para correrlo, hay que tener MySQL encendido. Desde la raíz del proyecto se puede levantar con Docker (`docker compose up -d`), que crea la base `cinema_app` y, en el primer arranque, carga los scripts de `sql/`. Si la base ya existía, esos mismos scripts (el esquema, los datos de prueba y los `alter` si hace falta) se pueden ejecutar en Navicat. Después, desde la carpeta `demo/`:

mvn clean javafx:run

La aplicación abre en la cartelera como invitado. La cuenta de administrador es admin@lumina.mx; la contraseña está en la configuración inicial (`sql/seed.sql`).

El código sigue la misma estructura que [javafx_maven_demo](https://github.com/manelpz/javafx_maven_demo): el proyecto Maven vive en la carpeta `demo/`, el paquete es `com.example`, las vistas FXML están en `demo/src/main/resources/views/` y se cargan con `/views/...`, la base de datos se abre desde `com.example.repository.DBConnection` y el punto de entrada es `com.example.Main`.
El diseño y diagramas UML siguen una estructura similar a [casoCinemex](https://github.com/anachiroo/casoCinemex.git): Se agregaron funciones extra que son detalladas en  `FUNCIONALIDADES.md`


**This product uses the TMDB API but is not endorsed or certified by TMDB.**
