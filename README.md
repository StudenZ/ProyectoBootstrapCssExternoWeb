# DarkKitchen - Sabor Oculto, Entrega Directa

Este proyecto es una plataforma web personal para **DarkKitchen**, una cocina oculta especializada en la elaboración y entrega a domicilio de hamburguesas artesanales premium. El diseño del sitio web sigue el enfoque **mobile-first** y está potenciado por estilos CSS estructurados externamente y componentes de **Bootstrap** adaptados a la identidad visual de la marca.

---

## Descripción
**DarkKitchen** es un modelo de negocio de comida ("dark kitchen" o cocina oculta) enfocado al delivery rápido. La web permite a los usuarios conocer la historia del negocio, explorar la carta y tabla comparativa de productos, filtrar y buscar platos específicos, registrarse, iniciar sesión y realizar pedidos detallados mediante un formulario interactivo.

## Objetivo
Integrar estilos CSS externos específicos, componentes interactivos de Bootstrap, un diseño adaptable (mobile-first) y la estructuración de la información del menú mediante formatos de intercambio de datos como **JSON** y **XML** para sentar las bases de una futura conexión dinámica con servidores y APIs.

## Tecnologías Utilizadas
- **HTML5**: Estructuración semántica limpia (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`).
- **CSS3 (Vanilla)**: Maquetación responsiva con Flexbox y CSS Grid, transiciones suaves, efectos al pasar el cursor (hover) y sombras dinámicas.
- **Bootstrap v5.3.3**: Framework CSS para soporte responsivo y componentes interactivos.
- **FontAwesome v6.5.0**: Biblioteca de iconos vectoriales para la interfaz de navegación y formularios.
- **JSON**: Formato de intercambio de datos estructurados para simular la base de datos del menú de platos.
- **XML**: Formato estructurado equivalente para la compatibilidad y representación semántica de datos.

---

## Estructura de Carpetas
```text
ProyectoWeb/
│
├── index.html                # Página principal (Inicio)
│
├── pages/                    # Páginas secundarias del sitio
│   ├── nosotros.html         # Historia y avance del proyecto
│   ├── servicios.html        # Catálogo, comparativa y modal de datos (Servicios)
│   ├── galeria.html          # Mosaico de promociones y combos
│   ├── buscar.html           # Panel de filtros y barra de búsqueda
│   ├── contacto.html         # Formulario de pedido e indicaciones de entrega
│   ├── login.html            # Acceso para clientes registrados
│   └── registro.html         # Creación de nuevas cuentas de usuario
│
├── css/                      # Hojas de estilo externas
│   ├── general.css           # Estilos compartidos globales y variables del diseño
│   ├── index.css             # Estilos específicos de la página de inicio
│   ├── nosotros.css          # Estilos específicos de la página nosotros (barra de progreso)
│   ├── servicios.css         # Estilos específicos del catálogo, tabla y modal de datos
│   ├── buscar.css            # Estilos del layout de filtros y buscador
│   ├── galeria.css           # Estilos del mosaico dinámico responsivo
│   └── contacto.css          # Estilos para el formulario de pedidos e iframe
│
├── img/                      # Recursos visuales (logotipos, iconos, hamburguesas)
│   ├── icon.ico              # Icono de la pestaña del navegador
│   ├── burger1.jpg           # Imagen de Classic Smash
│   ├── burger2.jpg           # Imagen de Bacon BBQ
│   ├── burger3.jpg           # Imagen de Monster Double
│   ├── fries.jpg             # Imagen de Dark Fries
│   ├── cocina1.png           # Imagen de cocina (preparación) [IA]
│   ├── cocina2.png           # Imagen de cocina (cheeseburger smash) [IA]
│   └── cocina3.png           # Imagen de cocina (mostrador y empaque) [IA]
│
├── video/                    # Recursos multimedia de preparación
│   ├── Un video de 10 segundos.mp4
│   └── videos cortos   10 segundos.mp4
│
├── data/                     # Formatos de intercambio de datos
│   ├── datos.json            # Estructura JSON de los productos del menú
│   └── datos.xml             # Estructura XML de los productos del menú
│
└── README.md                 # Documentación técnica del proyecto (este archivo)
```

---

## Páginas Disponibles
1. **Inicio (`index.html`)**: Presentación de la marca con un carrusel de imágenes de cocina activa, acceso rápido al menú, productos recomendados y preguntas frecuentes (FAQ) colapsables.
2. **Nosotros (`pages/nosotros.html`)**: Origen de DarkKitchen, calidad de los ingredientes y barra indicadora del avance de desarrollo.
3. **Servicios/Menú (`pages/servicios.html`)**: Catálogo detallado de hamburguesas y papas, tabla técnica comparativa de productos y panel modal de datos.
4. **Galería & Promociones (`pages/galeria.html`)**: Combos promocionales presentados mediante una cuadrícula asimétrica responsiva (CSS Grid).
5. **Buscar (`pages/buscar.html`)**: Sistema de búsqueda lateral con filtros rápidos por categoría, ingredientes y rangos de precio.
6. **Pedir Ahora (`pages/contacto.html`)**: Formulario completo para registrar un pedido, incluyendo datos personales, extras de hamburguesa, tipo de entrega (delivery o local), hora y mapa interactivo.
7. **Login (`pages/login.html`) y Registro (`pages/registro.html`)**: Vistas de acceso para clientes.

---

## Componentes Bootstrap Utilizados
Se incorporaron y personalizaron estéticamente los siguientes componentes clave de Bootstrap:
1. **Carousel** (en `index.html`): Muestra imágenes de la cocina en bucle automatizado de forma fluida.
2. **Accordion** (en `index.html`): Organiza las preguntas frecuentes (FAQ), colapsando el texto de respuesta y expandiéndose al hacer clic.
3. **Modal & Tabs** (en `pages/servicios.html`): Permite visualizar en una ventana emergente los datos estructurados en pestañas organizadas por formato (JSON, XML, Equivalencias).
4. **Alerts** (en `pages/contacto.html` y `pages/servicios.html`): Muestra notificaciones visuales prominentes (promoción de envío gratis y notas técnicas del proyecto).
5. **Cards** (en `index.html` y `pages/servicios.html`): Estructura responsiva de los platillos del catálogo, que se reajustan según el tamaño de la pantalla.
6. **Form Controls** (en `pages/contacto.html`, `pages/login.html` y `pages/registro.html`): Elementos de entrada de datos estandarizados y amigables.
7. **Table & Progress Bars** (en `pages/servicios.html`): Estructura la tabla comparativa de productos y añade mini barras indicadoras de popularidad.

---

## Explicación de los Archivos JSON y XML

Los archivos de intercambio de datos se encuentran dentro del directorio `data/` y simulan cómo se estructurarían los recursos del menú en un backend o servidor.

### Relación entre la Interfaz de Usuario y los Campos de Datos
La información que se muestra en las tarjetas de productos, la tabla comparativa de servicios y los formularios interactivos se relaciona directamente con los campos de datos estructurados de la siguiente manera:

| Elemento de la Interfaz | Campo JSON | Campo XML | Tipo de Dato | Propósito |
| :--- | :--- | :--- | :--- | :--- |
| **Nombre del producto** | `nombre` | `<nombre>` | String | Nombre visible del plato en la interfaz. |
| **Ingredientes / Detalle** | `descripcion` | `<descripcion>` | String | Párrafo informativo bajo el título del producto. |
| **Precio comercial** | `precio` | `<precio>` | Float / Decimal | Costo unitario del producto para transacciones. |
| **Imagen de portada** | `imagen` | `<imagen>` | String | Ruta física de la imagen del producto. |
| **Cantidad disponible** | `stock` | `<stock>` | Integer | Número de piezas disponibles (simulación de bodega). |
| **Nivel de popularidad** | `popularidad` | `<popularidad>` | Integer | Porcentaje para renderizar en barras de progreso. |
| **Clasificación del plato** | `categoria` | `<categoria>` | String | Filtro de agrupación (Hamburguesa / Acompañamiento). |

### Simulación y Conexión Futura
Actualmente, los datos están estáticos y escritos directamente en el HTML de las páginas. El archivo `datos.json` y `datos.xml` sirven para planificar la siguiente etapa, donde se empleará JavaScript moderno (`Fetch API`) para realizar llamadas asíncronas de manera local o consultar servicios web en la nube, reemplazando el contenido estático por renderizado dinámico.

---

## Instrucciones para Ejecutar el Proyecto
1. Descarga o clona la carpeta del proyecto en tu máquina local.
2. Abre cualquiera de las páginas HTML principales desde tu navegador web preferido:
   - Haz doble clic en el archivo raíz `index.html` para iniciar la navegación.
3. Para simular el flujo, navega por el menú de cabecera (`Nosotros`, `Servicios`, `Galería`, `Buscar`, `Pedir Ahora`).
4. Para visualizar la interactividad responsive (móvil, tableta o escritorio):
   - Presiona `F12` en el navegador para abrir las **Herramientas de Desarrollador**.
   - Haz clic en el botón de alternancia de vista de dispositivos móviles y selecciona tamaños como **375x667px** (móvil), **768x1024px** (tableta) o pantalla completa (escritorio).

---

## Autor
- **Estudiante**: Moises Valencia
- **Curso**: Desarrollo Web - Parcial Actual
