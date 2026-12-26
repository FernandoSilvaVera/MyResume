# Fernando Silva Vera

**Senior Software Engineer · AI Agent Developer**\
Madrid, España · Trabajo en remoto

[Perfil](#perfil) · [Trayectoria](#trayectoria) · [Competencias](#competencias) · [Formación y acreditaciones](#formación-y-acreditaciones) · [Actividad pública](#actividad-pública)

## Perfil

### Especialización

Llevo más de diez años desarrollando software. En [Synapsale](#synapsale) lidero a tres desarrolladores y automatizo el seguimiento comercial por correo, chat y LinkedIn en una plataforma de ventas B2B con IA. Antes trabajé en automoción y transporte.

Desarrollo herramientas para agentes de IA. En [Codex Cloud](#codex-cloud) programé en Go las herramientas que permiten a varios agentes trabajar en paralelo sobre un mismo repositorio.

### Contacto

[fernandosilv4c@gmail.com](mailto:fernandosilv4c@gmail.com) · [+34 679 78 42 71](tel:+34679784271) · [GitHub](https://github.com/FernandoSilvaVera) · [LinkedIn](https://www.linkedin.com/in/fernando-silva-6812bb176/) · [Web](https://cv.fernandosilvavera.com/)

### Idiomas

Mi idioma nativo es el español.

## Trayectoria

[Experiencia profesional](#experiencia-profesional) · [Proyectos personales](#proyectos-personales) · [Integraciones y datos](#integraciones-y-datos) · [Experiencia freelance](#experiencia-freelance)

### Experiencia profesional

#### Synapsale

**Technical Lead y Full Stack Developer** · Julio de 2025 – actualidad\
Plataforma SaaS B2B de ventas con IA

Lidero a tres desarrolladores. Diseñé la plataforma y automaticé el seguimiento comercial por correo, chat y LinkedIn. El equipo de ventas puede consultar las conversaciones de los tres canales en una sola bandeja de entrada.

Trabajo con Laravel, React y la API de OpenAI.

#### Imaweb / Nextlane

**Full Stack Developer .NET / PHP** · Junio de 2018 – junio de 2025\
Software para el sector de la automoción

Desarrollé APIs y microservicios en .NET para aplicaciones de automoción. Integré servicios externos en aplicaciones PHP con Laravel y automaticé los despliegues en Azure. Trabajé con SQL Server para la gestión de datos.

#### Accenture España

**Desarrollador .NET y Java** · Junio de 2015 – junio de 2018\
Consultoría tecnológica para sistemas de transporte

Integré sistemas de transporte mediante APIs REST con .NET y Java. Investigaba el origen de las incidencias en producción y comprobaba las correcciones con el equipo de soporte.

### Proyectos personales

#### Codex Cloud

**Abril de 2026 – actualidad** · Automatización con agentes de IA

Creé Codex Cloud para delegar tareas de desarrollo en varios agentes a la vez. Usé Git worktrees para que cada agente pueda modificar el código en un directorio independiente del mismo repositorio. Puedo consultar el avance de las tareas, revisar sus dependencias y decidir qué cambios se publican.

Implementé herramientas del Model Context Protocol (MCP) en Go para asignar tareas, intercambiar mensajes y consultar el progreso de los agentes. Desarrollé un catálogo de Agent Skills con control de versiones y una interfaz en Vue.js y TypeScript para asignarlas a cada agente.

Con CodexMobileControl gestiono navegadores aislados. Organicé las pestañas de Chrome por tarea y añadí la opción de tomar el control del navegador durante una revisión. Integré Jira, Airtable y Redmine en el flujo de trabajo. Utilizo Docker para ejecutar los servicios.

#### Resume

**Diciembre de 2026 – actualidad** · Aplicación web

Creé la versión actual de Resume para adaptar mi CV a cada puesto sin mantener varias copias de mi historial profesional. Separé la biografía y las imágenes de las plantillas y las reglas de presentación. Un agente lee el Markdown, selecciona las experiencias relevantes y redacta el CV para el puesto.

Definí ocho Agent Skills que cubren la preparación de la biografía, la composición del CV, la revisión y la publicación. La aplicación genera una web de solo lectura con Node.js y prepara los PDF con Playwright y Python. Los cinco diseños y las cuatro paletas de color permiten generar 20 variantes del mismo CV.

Las pruebas comprueban que se conserva el orden de las experiencias, que los enlaces funcionan y que los PDF en A4 no contienen páginas en blanco.

[Repositorio de Resume](https://github.com/FernandoSilvaVera/Resume) · [Agent Skills](https://github.com/FernandoSilvaVera/Resume/tree/master/.agents/skills) · [Pruebas](https://github.com/FernandoSilvaVera/Resume/blob/master/docs/testing/README.md)

#### Trackime

**Enero de 2018 – febrero de 2020** · Aplicación web

Creé un catálogo de anime en PHP y Laravel. Cada usuario podía filtrar las series por género, año y temporada, guardar las pendientes y marcar las terminadas. Añadí navegación entre episodios y usé Vue.js y Axios para cambiar el estado de una serie sin recargar la página.

[Repositorio de Trackime](https://github.com/FernandoSilvaVera/Trackime) · [Filtros del catálogo](https://github.com/FernandoSilvaVera/Trackime/blob/44e587037d2edb8dc84ac9372d058ebd1fc0b498/app/Http/Controllers/FilterController.php#L18-L67)

#### Snake-C

**Diciembre de 2017** · Juego de terminal

Programé el juego de la serpiente en C++ con ncurses e implementé la detección de colisiones.

[Repositorio de Snake-C](https://github.com/FernandoSilvaVera/Snake-C)

#### Tetris-C

**Diciembre de 2017** · Juego de terminal

Desarrollé un juego de bloques en C++ con ncurses. Implementé la rotación de piezas y el borrado de líneas completas.

[Repositorio de Tetris-C](https://github.com/FernandoSilvaVera/Tetris-C)

### Integraciones y datos

#### FacturaScripts · Servidor MCP

**Febrero de 2026** · Gestión empresarial

Desarrollé en TypeScript un servidor MCP con **12 herramientas** para consultar y gestionar datos en FacturaScripts. Permiten trabajar con presupuestos, pedidos, albaranes y facturas desde un agente de IA. Utilicé el SDK de MCP y Zod para validar las entradas. Añadí pruebas unitarias para los filtros de consulta y la gestión de documentos.

#### Jira · Consultas e integración con Codex

**Septiembre y diciembre de 2025** · Gestión de proyectos

Automaticé la extracción de tareas por proyecto y estado con consultas JQL y paginación. Después integré en Codex un conector MCP de terceros para Jira y configuré su ejecución con Docker.

#### Informes de empresas y empleo

**Abril de 2025** · Procesamiento de datos

Normalicé datos de empresas con Python y pandas. Configuré la lectura de registros de empleados en bloques de 100.000 filas para generar informes por empresa y país. También agrupé las empresas según la jerarquía de su actividad económica.

[Normalización de empresas](https://github.com/FernandoSilvaVera/scraping/blob/9073dcb5d97f4f020435083bea1b90303392e46f/normalize/companies.py) · [Generación de informes](https://github.com/FernandoSilvaVera/scraping/blob/9073dcb5d97f4f020435083bea1b90303392e46f/reports/generate_reports.py#L4-L71)

#### PrestaShop · Programa de fidelización

**Septiembre de 2024** · Comercio electrónico

Desarrollé un módulo en PHP y SQL que asigna puntos al validar un pedido. Los clientes pueden canjearlos por descuentos en el carrito de compra.

[Código del módulo de fidelización](https://github.com/FernandoSilvaVera/ps-fsilva-shakers/blob/4781cf5fd491457d619ef85e9982ab7e595192f3/ps_customer_loyalty.php#L68-L168)

#### GitAI · Síntesis de voz

**Marzo de 2024** · Audio con IA

Integré la API de voz de OpenAI en PHP para convertir texto en audio mediante peticiones HTTP con cURL.

[Repositorio de GitAI](https://github.com/FernandoSilvaVera/GitAI)

### Experiencia freelance

He trabajado en **al menos 19 proyectos** a través de ShakersWorks. Estos son doce de esos encargos.

#### Tecnocasa · Aplicación interna

**Diciembre de 2025** · Sector inmobiliario

Rediseñé una herramienta interna de Tecnocasa que también se implantó en Italia.

#### RedTeam Technology · Junno Power

**2024** · Energía solar

Desarrollé filtros en PHP para localizar fincas aptas para instalaciones fotovoltaicas. Automaticé la gestión de correos y participé en la importación de datos. Trabajé con GitLab.

#### Yocus Soccer · Desarrollo full stack

**2024** · Software deportivo

Desarrollé el backend en C# y maqueté las vistas con Vue.js y CSS. Completé cuatro hitos de desarrollo durante 2024. Trabajé en Linux.

#### Kontrology · Análisis de campañas

**2024** · Analítica de marketing

Desarrollé un proceso de extracción, transformación y carga (ETL) para analizar campañas y contactos comerciales. Migré los datos de las campañas a Power BI. El proyecto incluía Google Ads, APIs REST y Zapier.

#### Balinot Web Services · De Figma a Laravel Blade

**2024** · Desarrollo web

Convertí los diseños de Figma en 17 páginas HTML y las integré con Laravel Blade en la aplicación PHP del cliente. Entregué las páginas en dos fases, primero diez y después siete.

#### VRANDED Haus · Catálogos conectados a Airtable

**2024** · Integración de datos

Desarrollé un prototipo que reunía los catálogos de 15 sitios web en una base de datos conectada a Airtable. Trabajé con Python, PHP y JavaScript.

#### Galaicotec · Suscripciones con Stripe

**2024** · Pagos

Integré Stripe en la aplicación web y el CRM del cliente para gestionar cobros por suscripción. Trabajé con PHP, SQL y JavaScript.

#### Estudio de Creaciones del Sur · Tienda de moda

**2024** · Comercio electrónico

Personalicé una tienda de moda que ya estaba en funcionamiento y gestioné sus aplicaciones en Shopify.

#### Cibernova Labs · Tienda en Shopify

**Abril de 2024** · Comercio electrónico

Completé el desarrollo de una tienda en Shopify con JavaScript y Tailwind CSS.

#### Grupo ZAS · Impresión de pedidos

**Marzo de 2024** · Alimentación

Maqueté en HTML la plantilla que utilizaba un complemento de WordPress y WooCommerce para imprimir los pedidos de una empresa de alimentación.

#### CGD eLearning Center · Conversión de cursos y herramientas para Moodle

**2023** · Formación

Desarrollé un conversor de Word a HTML y SCORM con una interfaz gráfica para preparar cursos. Añadí lectura de texto, preguntas de tipo test y paginación. También desarrollé funciones de generación de informes e importación de PDF mediante complementos de Moodle. Trabajé con Python y PHP.

#### Aress · Desarrollo y soporte de CRM

**2023** · Gestión comercial

Desarrollé un módulo para el CRM del cliente con PHP y CodeIgniter. Trabajé con Bootstrap y Tailwind CSS en la interfaz y mantuve las aplicaciones web del cliente.

## Competencias

### Agentes de IA

Trabajo con Codex, Codex CLI, Claude y OpenCode. Utilizo la API de OpenAI en [Synapsale](#synapsale) y la he integrado en PHP para [convertir texto en audio](#gitai--síntesis-de-voz).

### Orquestación

Defino instrucciones en `AGENTS.md` y organizo tareas reutilizables con Agent Skills. En [Codex Cloud](#codex-cloud) coordino subagentes con herramientas MCP y espacios de trabajo Git independientes. También utilizo RAG para recuperar información relevante.

### Lenguajes

Trabajo con C#, PHP, Python, Go, TypeScript y JavaScript. Utilicé Java en [Accenture](#accenture-españa) y C++ en [Snake-C](#snake-c) y [Tetris-C](#tetris-c).

### Backend y APIs

Desarrollo APIs REST y microservicios con .NET y aplicaciones con ASP.NET Core y Laravel. He creado un [servidor MCP para FacturaScripts](#facturascripts--servidor-mcp) y he integrado un [conector existente para Jira](#jira--consultas-e-integración-con-codex).

### Frontend

Trabajo con React en [Synapsale](#synapsale) y con Vue.js y TypeScript en [Codex Cloud](#codex-cloud). También he desarrollado interfaces con Laravel Blade, HTML, CSS, Bootstrap y Tailwind CSS.

### Datos y caché

Trabajo con SQL Server y Redis. En [Kontrology](#kontrology--análisis-de-campañas) desarrollé un proceso ETL para Power BI. También he generado [informes con Python y pandas](#informes-de-empresas-y-empleo).

### Automatización y análisis de datos

Automaticé la consulta diaria de métricas de Google Ads para obtener las impresiones, los clics y el coste por clic de cada campaña.

Para el análisis geográfico implementé filtros que comparan parcelas con puntos, líneas y polígonos y explican por qué se descarta cada finca. Utilicé colas de Laravel para procesar referencias catastrales en segundo plano.

### Cloud

Utilizo Docker, Kubernetes, AWS y Azure. En Imaweb automaticé los despliegues en Azure.

### Pruebas y revisión

Escribo pruebas unitarias para herramientas MCP. En [Resume](#resume) utilizo Playwright para comprobar la web en distintos tamaños de pantalla y verifico la paginación de los PDF. En [Codex Cloud](#codex-cloud) incorporé la revisión humana al flujo de entrega de los agentes.

## Formación y acreditaciones

### Formación académica

De septiembre de 2012 a junio de 2014 estudié en Santo Domingo Savio, donde obtuve el título de **Desarrollo de Aplicaciones Multiplataforma**.

### Acreditaciones profesionales

En 2026 obtuve la acreditación **AI Native** de Shakers.

[Publicación sobre la acreditación](https://es.linkedin.com/posts/fernando-silva-vera-6812bb176_fernando-silva-vera-es-ai-native-ai-builder-activity-7538887209865871360-I0-5)

## Actividad pública

### Contribuciones en GitHub

Entre el 21 de diciembre de 2025 y el 24 de diciembre de 2026, mi perfil registró **39.069 contribuciones**.

[Actividad en GitHub de 2025](https://github.com/FernandoSilvaVera?tab=overview&from=2025-01-01&to=2025-12-31) · [Actividad en GitHub de 2026](https://github.com/FernandoSilvaVera?tab=overview&from=2026-01-01&to=2026-12-31)

### Reconocimientos

Git Wrapped me situó en el **0,5 % superior** en su edición de 2026.

[Perfil en Git Wrapped](https://git-wrapped.com/profiles/FernandoSilvaVera?theme=2)
