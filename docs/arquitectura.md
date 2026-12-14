# Arquitectura · Monitor de servicios

**Código fuente privado · Showcase.** Aquí se describe el flujo que ya está en producción y se puede ver en la demo. El workflow de n8n, las credenciales y los datos de operación no están en este repositorio.

Fuentes de lo que sigue, y nada más:

- El tablero en vivo: [https://cortechcol.com/monitor/](https://cortechcol.com/monitor/)
- La ficha del proyecto en [https://cortechcol.com/](https://cortechcol.com/), sección «Proyectos y demos en vivo»
- La página de soporte del portafolio, [https://cortechcol.com/soporte/](https://cortechcol.com/soporte/), que responde sobre los proyectos publicados, incluido el monitor de n8n

## Qué es el flujo

Un solo workflow de n8n. La demo lo etiqueta como **1 workflow · 3 triggers** y muestra cinco pasos, en este orden:

1. **Schedule**, cada 15 minutos.
2. **Checks**: HTTP, MariaDB, logs y la API de n8n.
3. **Code**: evalúa el resultado y guarda el historial en el static data del workflow.
4. **Gmail**: alertas y un resumen diario.
5. **Webhook**: el dashboard público.

La página no identifica por nombre el tercer trigger, aparte de esa etiqueta y de esta secuencia. Este documento no le inventa un nombre.

## Diagrama

```mermaid
flowchart TB
  SCH[Schedule cada 15 min] --> CHK[Checks]
  HTTP[Páginas HTTP] --> CHK
  DB[(MariaDB solo lectura)] --> CHK
  LOGS[Logs de PHP y nginx] --> CHK
  API[API de n8n] --> CHK
  META[Webhooks WhatsApp y Meta] --> CHK
  CHK --> CODE[Code: evalúa y guarda el historial en static data]
  CODE --> MAIL[Gmail: alertas y resumen diario]
  CODE --> DASH[Webhook: este dashboard]
```

El schedule dispara el ciclo. Los checks leen las páginas, las bases, los logs, la API de n8n y la salud de los webhooks. El nodo Code decide el estado y lo acumula en el static data, que es el historial que después pinta el tablero. Gmail recibe las alertas y el resumen diario. El webhook es el dashboard que se abre en el navegador.

## Qué revisa en cada plataforma

La página lo dice en una frase: disponibilidad y tiempo de respuesta de cada CRM y OCP, que cada base de datos responda, errores de PHP y nginx, ejecuciones fallidas de n8n y la salud de los webhooks de WhatsApp y Meta.

El detalle que el tablero publica por plataforma:

| Plataforma | Chequeos visibles |
| --- | --- |
| Arya | Página del CRM. Base principal y base de WhatsApp. Flujos n8n del agente de WhatsApp, del agente de Facebook (Meta) y del agente de Instagram (Meta). Webhook de WhatsApp / Meta en PHP. |
| Vacancol | Página de login y página de demo. Flujos n8n de buscar, puntuar y resumir; panel de vacantes; login y clientes; aplicar o descartar; respuestas de empresas por Gmail. |
| Avora IA | Páginas del CRM y del OCP. Base principal y base de WhatsApp. Webhook de WhatsApp / Meta. |
| Bogo AI | Página del CRM. Base principal y base de WhatsApp. Webhook de WhatsApp / Meta. |
| CardioIA | Páginas del CRM y del OCP. Base principal y base de WhatsApp. Webhook de WhatsApp / Meta. |
| BogoVIA | Página de la aplicación. |

Cada tarjeta muestra disponibilidad de 24 horas, disponibilidad desde el inicio (7 días), respuesta media, mínimo y máximo del día, y los errores de PHP, nginx y n8n de las últimas 24 horas. Los estados que usa el tablero son: operativo, con alertas, caído y sin datos.

La base se consulta con un usuario de solo lectura y sin acceso a los datos. El tablero publica cuántas tablas respondieron, no su contenido.

## Infraestructura que el tablero enseña

En la misma página, junto a las plataformas, hay una vista del servidor y del ecosistema n8n:

- VM Ubuntu con Docker Swarm (Easypanel).
- Servicios que marca como activos o no: nginx, PHP-FPM 8.5, MariaDB, el túnel público, Docker / Easypanel y el colector de métricas.
- Carga, RAM y disco de esa VM, y las ejecuciones de n8n de las últimas 24 horas (totales, fallidas y flujos con fallos).
- Incidentes recientes: cambios de estado que el flujo ya detectó (recuperaciones, alertas, lentitud o falta de respuesta HTTP).

Esas cifras cambian en cada chequeo. No forman parte de este repositorio.

## Qué no sale del servidor

Antes de publicar un error, el flujo limpia el mensaje: sin rutas, sin direcciones IP, sin tokens y sin datos personales. Esa limpieza es parte del diseño publicado, y es la razón por la que el tablero se puede dejar abierto.

Por lo mismo, este repositorio no trae:

- el export del workflow de n8n
- credenciales, tokens ni llaves
- direcciones IP, rutas del servidor ni cadenas de conexión
- datos de operación ni de personas

## Enlaces

- Demo: [https://cortechcol.com/monitor/](https://cortechcol.com/monitor/)
- Portafolio: [https://cortechcol.com/](https://cortechcol.com/)
- Autor: Nicolás Cortes Oviedo · [LinkedIn](https://www.linkedin.com/in/nicolas-cortes-oviedo) · [nicolasoviedo@cortechcol.com](mailto:nicolasoviedo@cortechcol.com)
- Perfil: [https://github.com/Nicoviedo68](https://github.com/Nicoviedo68)
