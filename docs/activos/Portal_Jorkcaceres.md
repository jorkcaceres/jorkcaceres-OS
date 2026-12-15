# Portal Jorkcáceres

**ID:** JC-001  
**Versión:** 1.3  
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

La Radiografía de un proceso es el nombre vigente de este módulo en todo el Portal: inicio público, vista del cliente, resultado, informe PDF, historial y administración. Sustituye a «Diagnóstico digital» (también llamado de madurez digital) porque el análisis se centra en **un proceso específico** y en su cuello de botella, no en una evaluación general del negocio.

**Transición (diciembre de 2026).** Cambió la comunicación; el modelo todavía no. Hasta que se cargue la nueva guía de análisis y respuesta desde Configuraciones, el motor conserva la lógica anterior descrita a continuación (seis ejes, escala de 0 a 5 y lectura de autoevaluación orientativa). Rutas, tablas y funciones mantienen sus nombres técnicos (`#diagnostico`, `#diagnosticos`, `#admin-diagnosticos`, `digital_diagnostics`, `digital-diagnostic`) para no romper datos ni enlaces. Los diagnósticos existentes se eliminaron con autorización del propietario.

Lógica vigente hasta el cambio de modelo. Ayuda al cliente a comprender sus prácticas digitales y decidir qué mejorar primero; es una autoevaluación orientativa y no equivale a una auditoría. El recorrido cubre seis ejes:

- dirección y prioridades;
- presencia y captación;
- clientes y fidelización;
- operación y herramientas;
- datos y decisiones;
- personas y cuidado digital.

La conversación no fuerza una cantidad fija de preguntas. Interpreta cada respuesta con el contexto acumulado y solicita una aclaración únicamente cuando falta una condición que cambia la calidad del resultado. El nombre técnico interno de la práctica no se muestra al cliente.

Antes de generar el informe, el sistema revisa la cobertura completa de los seis ejes. Cuando falta información relevante, explica qué necesita conocer; si todavía existe información insuficiente, permite continuar y conserva esa condición en el resultado.

Cada diagnóstico finalizado cuenta con URL propia y aparece en **Mis radiografías de procesos**. El historial muestra fecha, negocio, cobertura evaluable y versión del modelo, con una única acción para abrir el resultado.

### Modelo de decisión

La metodología del diagnóstico se administra desde Configuraciones como contenido versionado. Separa la guía de análisis de la guía de respuesta y permite mejorar criterios sin cambiar la interfaz en cada ajuste.

Las reglas vigentes son:

- distinguir evidencia confirmada, información parcial e información insuficiente;
- no inventar prácticas, cifras, herramientas ni resultados;
- evaluar cada práctica de 0 a 5 y promediar las dos prácticas del eje;
- utilizar los niveles No establecido, Inicial, Repetible, Definido, Medido y Optimizado;
- explicar los valores decimales como una posición entre dos niveles;
- vincular las prioridades al objetivo declarado y a la evidencia del negocio;
- sintetizar capacidades demostradas, cuello de botella y siguiente paso útil sin repetir la conversación.

Cada sesión conserva la versión activa al momento de comenzar. Los cambios posteriores se aplican a sesiones nuevas y no reescriben la metodología de resultados anteriores.

### Resultado e informe PDF

El resultado presenta:

- nombre del negocio y lectura principal;
- explicación de la escala de 0 a 5;
- gráfico radar y perfil de los seis ejes;
- síntesis de la evidencia compartida por práctica;
- tres próximos pasos conectados con el objetivo, una señal de avance y una frecuencia de revisión.

Las prioridades forman una secuencia: una acción prepara la siguiente y evita duplicar el mismo problema. El PDF utiliza una composición continua, texto alineado a la izquierda y menos tarjetas para reducir espacios vacíos y cortes innecesarios.

La plantilla del PDF debe revisarse periódicamente con resultados de distinta extensión. Antes de publicar cambios metodológicos se prueban, como mínimo, casos de servicios, comercio y profesional independiente.

### Administración escalable

- Clientes, Proyectos, Servicios, Pagos y Encuestas utilizan paginación de 10 registros.
- Clientes, Proyectos, Servicios y Pagos permiten filtrar por estado.
- Los filtros iniciales se administran desde Personalizar portal.
- «Mostrar todo» es el valor inicial seguro cuando no existe una decisión explícita.
- Panorama y Personalizar portal no se paginan porque no son listados operativos.
- El diagnóstico utiliza una ventana móvil de 24 horas para controlar consumo y estabilidad; la administración debe conservar visibilidad sobre los límites por usuario y globales.

## Operación y despliegue

- Los cambios se prueban primero en un entorno local o de prueba sin duplicar innecesariamente la operación real de Supabase.
- Un cambio en `main` activa la publicación automática, pero no se considera disponible hasta verificar producción.
- Los cambios estáticos relevantes incrementan la versión de los recursos para reducir problemas de caché.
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
- valida el recorrido completo de la radiografía: iniciar, responder los seis ejes, aclarar cuando corresponda, generar, descargar PDF, abrir la URL individual y regresar al historial;
- verifica que el informe no invente evidencia y que las prioridades respondan al objetivo declarado;
- fue probado en producción en el flujo afectado;
- su resultado y alcance se comunicaron con precisión.

## Roadmap

Las siguientes mejoras deben partir de necesidades reales de operación. Cada módulo nuevo debe definir antes de construirse: problema de negocio, usuario, datos, permisos, validaciones del servidor, experiencia móvil, protección contra abuso y criterio de aceptación.

Para la Radiografía de un proceso se prioriza:

- cargar la guía de análisis y la guía de respuesta del nuevo modelo desde Configuraciones y retirar la etiqueta «6 Ejes» y la lectura de «autoevaluación orientativa»;

- reforzar la clasificación de objetivos comerciales;
- hacer más estricta la lectura principal para sintetizar fortaleza, cuello de botella y decisión siguiente;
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

## Relación con otros documentos

- [Activos Digitales](../Activos_Digitales.md)
- [Soluciones Digitales](../capacidades/Soluciones_Digitales.md)
- [Método](../identidad/Metodo.md)
- [Revisión de Conocimiento](../conocimiento/Revision_de_Conocimiento.md)

## Historial de cambios

### 1.3

- Cambio de comunicación de «Diagnóstico digital» a «Radiografía de un proceso» en inicio, vista del cliente, resultado, PDF y administración.
- Eliminación de los diagnósticos existentes y registro de la transición: modelo de seis ejes vigente hasta cargar la nueva guía.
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


