<p align="center">
  <a href="https://cortechcol.com/monitor/">
    <img src="assets/banner.svg" alt="Monitor de servicios, de Cortech. Diagnostica fallos en tiempo real y avisa antes de que afecten la operación." width="100%">
  </a>
</p>

<h1 align="center">Monitor de servicios</h1>

<p align="center">
  Centro de monitoreo de las plataformas de Cortech, orquestado con un solo flujo de n8n.<br>
  Diagnostica fallos en tiempo real y avisa antes de que afecten la operación.
</p>

<p align="center">
  <a href="https://cortechcol.com/monitor/"><img src="https://img.shields.io/badge/n8n-1%20workflow-22d3ee?style=for-the-badge&logo=n8n&logoColor=040814" alt="n8n, un workflow"></a>
  <img src="https://img.shields.io/badge/MariaDB-solo%20lectura-a78bfa?style=for-the-badge&logo=mariadb&logoColor=040814" alt="MariaDB, solo lectura">
  <img src="https://img.shields.io/badge/nginx-logs-22d3ee?style=for-the-badge&logo=nginx&logoColor=040814" alt="nginx">
  <img src="https://img.shields.io/badge/Gmail-alertas-a78bfa?style=for-the-badge&logo=gmail&logoColor=040814" alt="Gmail, alertas">
  <img src="https://img.shields.io/badge/Docker-Swarm-22d3ee?style=for-the-badge&logo=docker&logoColor=040814" alt="Docker Swarm">
  <img src="https://img.shields.io/badge/estado-En%20producci%C3%B3n-16a34a?style=for-the-badge" alt="Estado: En producción">
  <a href="https://cortechcol.com/monitor/"><img src="https://img.shields.io/badge/demo-En%20vivo-a78bfa?style=for-the-badge" alt="Demo en vivo"></a>
</p>

<p align="center">
  <a href="https://cortechcol.com/monitor/"><strong>Abrir la demo en vivo</strong></a>
  ·
  <a href="https://cortechcol.com/">cortechcol.com</a>
  ·
  <a href="docs/arquitectura.md">Ver la arquitectura</a>
</p>

> **Código fuente privado · Showcase.** El flujo de n8n, las credenciales y los datos de operación viven en un servidor privado. Este repositorio es la vitrina del proyecto: no incluye el código de producción ni hay que clonar nada para verlo funcionar.

<p align="center">
  <img src="assets/demo.gif" alt="Recorrido del centro de monitoreo publicado en cortechcol.com/monitor: disponibilidad, estado de las plataformas y próximo chequeo." width="380">
</p>

<p align="center"><sub>Recorrido de la demo pública. El tablero se actualiza con cada chequeo.</sub></p>

## Qué es

Monitor de servicios es el centro de monitoreo de [Cortech](https://cortechcol.com/). Es un tablero en vivo, construido con n8n, que observa la disponibilidad, el rendimiento, las bases de datos, las integraciones y los errores de las plataformas del portafolio.

La página pública lo resume así: observabilidad en tiempo real, orquestada de punta a punta con un flujo de n8n. El chequeo corre cada 15 minutos. El propio tablero indica cuándo fue el último, cuándo es el siguiente y cuántas plataformas están operativas.

## Problema que resuelve

Las plataformas dependen de que la página responda, de que la base de datos conteste, de que los webhooks de WhatsApp y Meta sigan vivos y de que los flujos de n8n no se queden fallando. Si eso se revisa a mano, el fallo aparece cuando la operación ya lo está sintiendo.

Este monitor hace el chequeo solo, deja el estado a la vista y envía alertas y un resumen diario por Gmail.

## Funcionalidades clave

Todo lo de esta lista está en el [tablero público](https://cortechcol.com/monitor/):

- Disponibilidad y tiempo de respuesta de cada CRM, OCP o aplicación, con ventana de 24 horas y desde el inicio (7 días).
- Estados por plataforma: operativo, con alertas, caído o sin datos.
- Chequeo de MariaDB con un usuario de solo lectura, sin acceso a los datos.
- Errores de PHP, nginx y n8n en las últimas 24 horas.
- Salud de los webhooks de WhatsApp y Meta, y si los flujos de n8n de cada plataforma están activos.
- Historial de la evaluación en el static data del workflow.
- Alertas y resumen diario por Gmail.
- Incidentes recientes: los cambios de estado que el flujo detecta.
- Vista del servidor: VM Ubuntu con Docker Swarm (Easypanel), nginx, PHP-FPM 8.5, MariaDB, el túnel público, Docker / Easypanel y el colector de métricas.
- Los mensajes de error se limpian antes de publicarse: sin rutas, direcciones IP, tokens ni datos personales.

Plataformas que el tablero vigila hoy:

| Plataforma | Qué muestra el chequeo |
| --- | --- |
| Arya | Página del CRM, base principal, base de WhatsApp, agentes n8n de WhatsApp, Facebook e Instagram, y el webhook de WhatsApp / Meta. |
| Vacancol | Páginas de login y demo, y los flujos n8n de búsqueda, panel, login, aplicar o descartar, y respuestas de empresas por Gmail. |
| Avora IA | Páginas del CRM y del OCP, bases de datos y webhook de WhatsApp / Meta. |
| Bogo AI | Página del CRM, bases de datos y webhook de WhatsApp / Meta. |
| CardioIA | Páginas del CRM y del OCP, bases de datos y webhook de WhatsApp / Meta. |
| BogoVIA | Página de la aplicación. |

## Cómo funciona

La demo lo presenta como **un solo flujo de n8n** (`1 workflow · 3 triggers`) y muestra esta secuencia:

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

1. **Schedule**, cada 15 minutos.
2. **Checks** de HTTP, MariaDB, logs y la API de n8n.
3. **Code**: evalúa el resultado y guarda el historial en el static data del workflow.
4. **Gmail**: alertas y resumen diario.
5. **Webhook**: este dashboard.

El sitio declara tres triggers y no nombra el tercero aparte de esta secuencia. El diagrama se queda con lo que la página sí muestra. El detalle está en [docs/arquitectura.md](docs/arquitectura.md).

## Stack

| Pieza | Para qué entra |
| --- | --- |
| n8n | Un workflow. Programa el chequeo, evalúa, guarda el historial, avisa y publica el tablero. |
| MariaDB | Confirma que cada base responda. Usuario de solo lectura, sin acceso a los datos. |
| PHP y nginx | Errores de la aplicación y del servidor web. PHP-FPM 8.5 aparece en la vista del servidor. |
| API de n8n | Ejecuciones fallidas de los flujos. |
| Gmail | Alertas cuando cambia el estado y resumen diario. |
| Webhook | Sirve el dashboard público. |
| Ubuntu, Docker Swarm y Easypanel | Servidor que el tablero muestra, junto con nginx, MariaDB, el túnel público y el colector de métricas. |

## Demo en vivo

El tablero está publicado y no pide registro:

**[https://cortechcol.com/monitor/](https://cortechcol.com/monitor/)**

La ficha del proyecto en el portafolio está en [cortechcol.com](https://cortechcol.com/), dentro de «Proyectos y demos en vivo». Ahí figura como caso de producción: *Monitor de servicios · n8n*.

## Capturas

<p align="center">
  <img src="assets/demo.gif" alt="GIF del centro de monitoreo de Cortech: anillo de disponibilidad, plataformas operativas y hora del próximo chequeo." width="380">
</p>

El recorrido corresponde a la demo pública. Las cifras de la captura (disponibilidad, tiempos, hora del chequeo) son las de ese momento: el tablero las vuelve a calcular en cada ciclo de 15 minutos.

## Autor

**Nicolás Cortes Oviedo** · Cortech · AI Automation

- Sitio: [https://cortechcol.com](https://cortechcol.com)
- LinkedIn: [https://www.linkedin.com/in/nicolas-cortes-oviedo](https://www.linkedin.com/in/nicolas-cortes-oviedo)
- Correo: [nicolasoviedo@cortechcol.com](mailto:nicolasoviedo@cortechcol.com)

El centro de monitoreo público está firmado como diseñado y construido por Nicolás Cortes Oviedo.

Parte del portafolio en GitHub: **[github.com/Nicoviedo68](https://github.com/Nicoviedo68)**
