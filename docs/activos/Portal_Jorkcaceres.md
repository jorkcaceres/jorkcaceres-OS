# Portal Jorkcáceres

**ID:** JC-001  
**Versión:** 1.5  
**Estado:** Consolidado

## Objetivo

Dar continuidad a la relación con clientes después del contacto inicial mediante una plataforma propia, clara y segura para consultar información, recoger retroalimentación y orientar decisiones mediante una Radiografía de un proceso.

El portal complementa el sitio web público: el sitio presenta la oferta y facilita el contacto; el portal sostiene la relación y la trazabilidad operativa.

## Problema que resuelve

Centraliza información que de otro modo quedaría dispersa entre mensajes, archivos y herramientas: clientes, accesos, proyectos, servicios recurrentes, pagos, comprobantes, encuestas y configuraciones operativas.

## Alcance funcional

El activo reúne tres experiencias bajo una misma identidad:

- una experiencia pública, ligera y sin inicio de sesión para encuestas;
- un área autenticada donde cada cliente consulta únicamente sus proyectos, servicios, pagos, comprobantes, respuestas y radiografías de procesos;
- un área administrativa para crear, asociar, editar y confirmar información operativa.

## Modelo de información

- **Contacto o cliente:** persona o empresa con nombre, correo, teléfono y empresa; puede existir sin acceso al portal.
- **Usuario del portal:** cuenta autenticada vinculada a un cliente cuando se concede acceso.
- **Proyecto:** trabajo asociado a un cliente, con código automático, servicio, estado, fechas, carpeta compartida y observaciones.
- **Servicio:** prestación recurrente asociada a un cliente, con nombre abierto, recurrencia administrable, valor, fecha de renovación, estado y observaciones.
- **Pago:** registro financiero de un proyecto o de la renovación confirmada de un servicio, con tipo, monto, estado, fecha y comprobante opcional.
- **Respuesta CSAT:** encuesta pública que se asocia automáticamente al cliente cuando el correo coincide.
- **Radiografía de un proceso:** análisis orientativo de un proceso concreto del negocio, asociado al cliente, con conversación, resultado individual e informe PDF. Reemplaza el comunicado «Diagnóstico digital» (ver Transición).
- **Versión del modelo:** copia de la guía de análisis y respuesta activa al iniciar una sesión, conservada para la trazabilidad metodológica.
- **Configuración:** servicios, tipos de pago e imágenes de bienvenida administrables desde la aplicación.

Crear un cliente no implica crearle acceso. El administrador concede o revoca ese acceso de forma explícita y conserva la responsabilidad de modificar la información operativa.

## Arquitectura implementada

- frontend estático de una sola página para navegación, formularios y visualización;
- Supabase para autenticación, base de datos, almacenamiento privado y funciones de servidor;
- GitHub para versionamiento;
- Hostinger para despliegue automático desde `main`.

Esta arquitectura describe la implementación actual. Los proveedores pueden cambiar; las decisiones reutilizables son separar responsabilidades, validar operaciones sensibles en el servidor y verificar cada despliegue.

## Identidad visual implementada

- azul marino `#0D378C` para acciones;
- azul cielo `#6BA5F2` como acento ocasional;
- gris claro `#F2F2F0` para fondos;
- blanco para tarjetas y negro para texto principal;
- Inter Tight como tipografía de referencia.

Las tarjetas permanecen blancas; los indicadores destacados pueden usar azul marino con texto blanco. La imagen de bienvenida se administra desde el portal y utiliza como referencia una proporción vertical 4:5 para conservar su utilidad en escritorio y móvil.

## Experiencia validada

- Diseñar primero para móvil y conservar la misma lógica visual en escritorio.
- Preferir tarjetas y jerarquía clara sobre tablas anchas.
- Ajustar los botones a su contenido y evitar acciones redundantes.
- Usar iconos SVG para funciones, evitando símbolos cuya apariencia cambie entre sistemas.
- Hacer clicables los breadcrumbs y mantener una navegación comprensible.
- Diseñar modales con desplazamiento interno y acciones siempre visibles.
- Solicitar únicamente datos que el usuario puede conocer en ese momento.
- Mostrar un estado visible mientras cada acción se procesa.
- Incorporar paginación antes de que el crecimiento vuelva ilegible una lista.
- Mantener los acordeones administrativos cerrados al iniciar para reducir ruido visual.
- Permitir filtros predeterminados configurables sin eliminar la opción «Mostrar todo».

## Seguridad validada

- Mantener RLS activo y basar las políticas en la propiedad real de los datos.
- Validar sesión, rol y reglas de negocio en el servidor para operaciones administrativas.
- No usar metadatos editables por el usuario como fuente de autorización.
- No exponer claves privilegiadas ni secretos en el navegador, el repositorio o conversaciones.
- Proteger formularios públicos y autenticación contra abuso; en la implementación actual se utiliza Cloudflare Turnstile.
- Validar en `submit-csat` el token de Turnstile, el origen, el dominio y los campos antes de insertar una respuesta.
- Guardar comprobantes en almacenamiento privado y entregarlos mediante enlaces firmados de duración limitada.
- Revocar sesiones antes de eliminar usuarios y excluir expresamente las cuentas administrativas de una limpieza.

## Patrones funcionales reutilizables

### Acceso de clientes

Una cuenta temporal se comunica una sola vez, permite copiarse mediante un icono SVG y se cierra con una única acción. Un contacto sin acceso puede recibirlo posteriormente. El cliente puede cambiar su contraseña y el sistema solicita el cambio cuando detecta una clave temporal.

### Proyectos y pagos

Los códigos se generan automáticamente. Los servicios y tipos de pago se administran como catálogos y sus opciones comienzan minimizadas para no sobrecargar la interfaz. La carpeta compartida de un proyecto se abre directamente, sin una acción adicional para copiar el enlace.

Un pago pendiente no solicita fecha ni comprobante; esos campos aparecen y son obligatorios al confirmarlo. Los comprobantes se visualizan y descargan mediante enlaces temporales. En escritorio, la tarjeta prioriza identificación y monto a la izquierda, y estado y comprobante a la derecha; en móvil apila la información sin perder jerarquía.

La vista Pagos reúne los pagos de proyectos y las renovaciones confirmadas de servicios. La consolidación evita fragmentar el seguimiento financiero por módulo y conserva el origen de cada pago.

### Servicios

Servicios administra prestaciones recurrentes como hosting, dominio, SSL, correo electrónico o combinaciones comerciales con nombre abierto.

- Cada servicio se asocia a un cliente y registra recurrencia, valor, fecha de renovación y observaciones.
- Las recurrencias se configuran por días, meses o años desde la administración.
- Los estados **Programado**, **Próximo a vencer** y **Vencido** se calculan a partir de la fecha; **Renovado** se confirma administrativamente.
- Al confirmar una renovación se conserva el comprobante PNG y se programa la siguiente fecha según la recurrencia.
- Inactivar un servicio cancela renovaciones y cobros futuros, pero conserva para el cliente el servicio y sus comprobantes confirmados como historial.

### Panorama

Panorama prioriza decisiones administrativas en lugar de limitarse a mostrar totales. Destaca renovaciones próximas o vencidas, pagos pendientes, proyectos pausados, estado general de proyectos, servicios activos e inactivos y resumen de cobros.

### Encuesta CSAT

La encuesta es breve, pública y útil para clientes o contactos. El correo permite asociar posteriormente la respuesta.

- **CSAT:** porcentaje de respuestas con satisfacción 4 o 5.
- **Promedio de satisfacción:** media de la escala de 1 a 5.
- **Cumplimiento de expectativas:** porcentaje de «Sí, completamente» y «En gran parte».
- **Intención de recompra:** porcentaje de «Sí».
- **Observación:** campo opcional para contexto cualitativo.

La administración puede sincronizar respuestas públicas con clientes mediante coincidencia de correo:

- la sincronización parcial revisa respuestas nuevas sin asociación;
- la sincronización completa revisa las coincidencias actuales y recupera respuestas anteriores a la creación del cliente.

La respuesta asociada permanece disponible en el historial del cliente. La consistencia del correo es una responsabilidad operativa de la administración.

### Radiografía de un proceso

La Radiografía de un proceso es el módulo de análisis del Portal: inicio público, vista del cliente, resultado, informe PDF, historial y administración. Sustituye al «Diagnóstico digital» (de madurez digital, seis ejes) porque analiza **un proceso específico** y su cuello de botella, no una evaluación general del negocio. Lo conduce la persona responsable del proceso, que no necesita conocer el resto del negocio.

La conversación reúne siete datos mínimos: proceso y responsable, qué lo activa y qué espera lograr, pasos con personas y herramientas, frecuencia o volumen, tiempo y costo de hoy, esperas o errores, y qué pasa cuando falla. Se cierra sola cuando conoce proceso, pasos y dónde se atora. Lo que no se dijo queda «por medir» y no se inventa. Antes de cerrar, una verificación revisa que las cifras sean coherentes entre sí (por ejemplo, cantidad por tiempo frente al tiempo total); si encuentra una contradicción, hace una sola pregunta de confirmación, usa la corrección de la persona y deja lo que no se aclare como «por confirmar». Cada pregunta es una sola, sin opciones.

La caja de respuesta se envía con Enter; Shift + Enter o Alt + Enter agregan una línea y la caja crece con el texto. En pantallas táctiles Enter hace salto de línea y se envía con el botón.

El informe, de máximo dos páginas, contiene: lectura principal, mapa del proceso, dónde se atora y su causa, tres mejoras (con tipo de solución, esfuerzo e impacto), línea base, victoria rápida de la semana, lo que falta por medir y un siguiente paso solo cuando lo amerite. Ese cierre aparece únicamente si alguna mejora requiere una herramienta a la medida o conectar sistemas, o si el cuello de botella no se resuelve con lo que la persona ya tiene; es una sola frase que invita a conversarlo por WhatsApp, sin precios ni lenguaje comercial. Con pocos datos (un solo paso, o sin volumen, tiempo ni costo) el informe se declara preliminar y su primera mejora es medir antes de optimizar. No usa puntajes de madurez, radar ni comparaciones con otras empresas. Cada cita debe existir en lo dicho por la persona y las cifras deben ser suyas.

Nombres técnicos conservados para no romper datos ni enlaces: `#diagnostico`, `#diagnosticos`, `#admin-diagnosticos`, `digital_diagnostics` y la función `digital-diagnostic`. Los diagnósticos anteriores se eliminaron con autorización del propietario.

### Modelo de decisión

La metodología se administra desde Configuraciones como contenido versionado: una guía de análisis (qué preguntar, cómo reconstruir el mapa, causas, mejoras, línea base y reglas de evidencia) y una guía de respuesta (forma y estilo del informe). Permite mejorar el criterio sin desplegar. Cada sesión conserva la versión activa al comenzar; los cambios posteriores solo afectan a sesiones nuevas.

La guía de análisis puede incluir la sección «Verificación antes de cerrar» con las reglas de coherencia. El servidor la lee y ejecuta la revisión como un paso aparte, porque una guía no calcula de forma fiable; las reglas siguen siendo editables desde Configuraciones y, si la sección no existe, no se verifica. Cada informe conserva la versión de las guías con que se hizo, y el historial la muestra.

El código fija la forma de los datos y la evidencia (cada cita debe existir literalmente en lo dicho por la persona y las cifras deben ser suyas; los pasos sin cita se omiten): los siete datos mínimos, las causas posibles (falta de información, trabajo manual repetitivo, dependencia de una persona, decisión sin criterio, herramientas desconectadas), los tipos de solución (IA, automatización, cambio de proceso, herramienta a la medida) y los límites de la conversación. Cambiar las secciones del informe sí requiere desplegar.

### Resultado e informe PDF

El resultado presenta el informe descrito arriba, en pantalla y en PDF de dos páginas, sin radar ni escalas. El PDF muestra el mapa como un flujo de pasos numerados y conectados, las mejoras con etiquetas de tipo, esfuerzo e impacto, y la línea base, la victoria rápida y el cierre en tarjetas. No muestra información interna (versión del modelo ni identificador). El caso extremo, con todos los campos al máximo, puede ocupar tres páginas. Se conserva en el historial del cliente, con URL propia. Antes de publicar cambios en la guía de respuesta se prueban procesos de servicios, comercio y profesional independiente, y se revisa que el PDF no pase de dos páginas.

### Administración escalable

- Clientes, Proyectos, Servicios, Pagos y Encuestas utilizan paginación de 10 registros.
- Clientes, Proyectos, Servicios y Pagos permiten filtrar por estado.
- Los filtros iniciales se administran desde Personalizar portal.
- «Mostrar todo» es el valor inicial seguro cuando no existe una decisión explícita.
- Panorama y Personalizar portal no se paginan porque no son listados operativos.
- La radiografía utiliza una ventana móvil de 24 horas para controlar consumo y estabilidad; la administración debe conservar visibilidad sobre los límites por usuario y globales.

## Operación y despliegue

- Los cambios se prueban primero en un entorno local o de prueba sin duplicar innecesariamente la operación real de Supabase.
- Un cambio en `main` activa la publicación automática, pero no se considera disponible hasta verificar producción.
- Los cambios estáticos relevantes incrementan la versión de los recursos para reducir problemas de caché. La página de entrada se revalida siempre (`Cache-Control: no-cache`) para que nadie conserve una versión anterior del portal.
- Cada commit representa una unidad coherente de cambio.
- Base de datos, secretos y funciones de servidor tienen un ciclo de despliegue propio que debe coordinarse con el frontend.
- Después de publicar se prueba el flujo modificado y, ante fallos, se revisa el registro de compilación.
- Los eventos de inicio de sesión registran fecha y hora para permitir métricas de uso agregadas sin capturar información innecesaria.
- Las modificaciones sustanciales del modelo de decisión crean una nueva versión y se prueban antes de aplicarse a sesiones nuevas.

## Criterio de terminado

Un cambio está terminado cuando:

- funciona en móvil y escritorio;
- mantiene acciones claras, estados de carga y navegación predecible;
- respeta permisos reales y almacenamiento privado;
- cubre datos vacíos y errores esperados;
- prueba creación, modificación, cambio de estado, visibilidad del cliente, permisos administrativos y manejo de errores en cada módulo;
- valida como flujo completo las integraciones entre frontend, RLS, Edge Functions, Storage y CORS;
- incluye pruebas en el navegador y dispositivo móvil usados por el cliente, especialmente para fechas y controles nativos;
- prioriza los flujos que modifican datos: clientes, proyectos, servicios, pagos, comprobantes y encuestas;
- comprueba la regresión de los módulos existentes antes de publicar;
- valida el recorrido completo de la radiografía: iniciar, describir un proceso, generar, descargar PDF, abrir la URL individual y regresar al historial;
- verifica que el informe no invente evidencia y que las prioridades respondan al objetivo declarado;
- fue probado en producción en el flujo afectado;
- su resultado y alcance se comunicaron con precisión.

## Roadmap

Las siguientes mejoras deben partir de necesidades reales de operación. Cada módulo nuevo debe definir antes de construirse: problema de negocio, usuario, datos, permisos, validaciones del servidor, experiencia móvil, protección contra abuso y criterio de aceptación.

Para la Radiografía de un proceso se prioriza:

- revisar una muestra de informes reales y llevar el feedback de las personas a las guías (el recorrido completo ya se validó con un caso real el 14 de diciembre de 2026);
- reforzar la clasificación de objetivos comerciales;
- hacer más estricta la lectura principal para que no prometa más de lo que proponen las mejoras;
- ampliar el modelo con ejemplos de evidencia suficiente e insuficiente;
- mantener revisión mensual de una muestra de resultados y revisión trimestral de navegación, PDF y comprensión con usuarios reales.

## Aprendizajes

- La seguridad forma parte del diseño del flujo y no se agrega al final.
- La separación entre contacto y usuario evita conceder acceso por accidente.
- Los estados de los datos deben determinar qué campos y acciones son pertinentes.
- Una automatización de despliegue reduce pasos, pero no reemplaza la verificación.
- La experiencia del cliente mejora cuando consulta información clara y la administración conserva el control operativo.
- Los estados dependientes del tiempo deben calcularse desde la fecha y la configuración, no seleccionarse manualmente.
- Inactivar una operación futura no implica eliminar su historia; la evidencia confirmada debe conservarse.
- Los pagos de distintos módulos deben reunirse en una vista común cuando representan el mismo proceso de consulta y control.
- Los filtros predeterminados deben ser configurables y reversibles; una optimización diaria no debe ocultar información definitivamente.
- La paginación temprana protege la legibilidad y el rendimiento antes de que el volumen se convierta en un problema.
- Una prueba aislada no valida una integración; los flujos que combinan interfaz, permisos, funciones y almacenamiento deben probarse de extremo a extremo.
- Una conversación adaptable produce mejores resultados que un cuestionario rígido cuando las aclaraciones responden a vacíos determinantes.
- Versionar la metodología permite mejorar el criterio sin perder trazabilidad de resultados anteriores.
- Un informe útil diferencia evidencia, información parcial e insuficiencia y convierte el análisis en una secuencia accionable.
- Las reglas de comportamiento de un modelo viven en contenido editable y versionado; lo que exige cálculo o garantías (cifras coherentes, citas literales) se verifica en código, con reglas que el propietario sigue controlando.
- Un modelo se prueba con sesiones ficticias identificables, comparando versiones de las guías sobre los mismos casos; al terminar se borran con autorización y se comprueba el despliegue contra el código publicado.
- El cliente solo ve lo que le sirve: las etiquetas internas, las versiones técnicas y los identificadores quedan fuera del informe.
- Una pregunta a la vez, sin opciones, y un informe preliminar honesto valen más que un informe completo con datos supuestos.

## Relación con otros documentos

- [Activos Digitales](../Activos_Digitales.md)
- [Soluciones Digitales](../capacidades/Soluciones_Digitales.md)
- [Método](../identidad/Metodo.md)
- [Revisión de Conocimiento](../conocimiento/Revision_de_Conocimiento.md)

## Historial de cambios

### 1.5

- Guías 2.1.2: verificación de coherencia antes de cerrar, una sola pregunta de confirmación, informe preliminar con pocos datos y siguiente paso con WhatsApp solo cuando lo amerite.
- Validación de evidencia más tolerante a mayúsculas y espacios, con un reintento que recibe el motivo del rechazo; pasos sin cita omitidos.
- PDF rediseñado en dos páginas: mapa visual, etiquetas de esfuerzo e impacto y sin información interna.
- Caja de respuesta con Enter para enviar; el historial muestra la versión de las guías; la página de entrada se revalida siempre.
- Eliminación de las sesiones de prueba con autorización del propietario y validación del recorrido completo con un caso real.

### 1.4

- Nuevo motor de la Radiografía de un proceso: conversación sobre un proceso, informe de dos páginas guiado por las guías de Configuraciones, sin ejes ni puntajes.
- Reescritura de las pruebas del módulo.

### 1.3

- Cambio de comunicación de «Diagnóstico digital» a «Radiografía de un proceso» en inicio, vista del cliente, resultado, PDF y administración.
- Eliminación de los diagnósticos existentes con autorización del propietario.
- Publicación en `main` del Portal (commit `f995fc3`).

### 1.2

- Incorporación del Diagnóstico digital de seis ejes, conversación adaptable y revisión de cobertura.
- Registro del Modelo de decisión editable y versionado.
- Consolidación del resultado individual, historial y criterios del informe PDF.

### 1.1

- Incorporación de Servicios, pagos unificados, Panorama, sincronización CSAT, paginación, filtros administrables y registro de accesos.
- Consolidación de aprendizajes sobre estados calculados, conservación histórica, pruebas de integración, compatibilidad móvil y control de caché.

### 1.0

- Registro inicial del activo y consolidación de los aprendizajes de su creación, desarrollo e implementación.


