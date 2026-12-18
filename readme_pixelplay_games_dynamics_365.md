# 🎮 PixelPlay Service — Dynamics 365 Customer Service

Proyecto integral de diseño, configuración y personalización de **Dynamics 365 Customer Service** para el servicio de atención al cliente de **PixelPlay Games, S.L.** (cadena española de videojuegos con 14 tiendas físicas, venta online y 38 agentes en Madrid y Valencia).

La solución no administrada **`PixelPlay Service`** (prefijo de editor **`ppg`**) resuelve los **11 problemas operativos** detectados tras el colapso del último lanzamiento de consola (9.400 contactos en 72 h y 3,5 días de espera media).

## 📋 Tabla de Contenidos

1. [Arquitectura y Bloques Implementados](#-arquitectura-y-bloques-implementados)
2. [Acuerdos de Nivel de Servicio (SLA)](#-acuerdos-de-nivel-de-servicio-sla)
3. [Automatizaciones y Flujos (Power Automate)](#-automatizaciones-y-flujos-power-automate)
4. [Casos de Prueba de Demostración](#-casos-de-prueba-de-demostración)
5. [Respuesta a la Pregunta de Reflexión](#-respuesta-a-la-pregunta-de-reflexión)
6. [Estructura del Repositorio](#-estructura-del-repositorio)
7. [Créditos y Equipo](#-créditos-y-equipo)

## 🏗️ Arquitectura y Bloques Implementados

| Bloque | Módulo / Funcionalidad | Problemas que resuelve |
| :--- | :--- | :--- |
| **Bloque 0** | Solución no administrada `PixelPlay Service` (`ppg`) aislada de la solución predeterminada. | Base arquitectónica |
| **Bloque 1** | **Estructura y Seguridad:** Unidad raíz `PixelPlay` + subunidades `Madrid` y `Valencia`. 5 equipos propietarios (*Front, Pedidos y devoluciones, Soporte técnico, Cuentas empresa, Supervisión*). Rol personalizado **Agente PixelPlay** (lectura global, escritura por BU) y perfil de seguridad de columna en *Importe de reembolso*. | Problemas 3 y 10 |
| **Bloque 2** | **Datos Maestros:** Catálogo jerárquico con 5 familias y 6 productos (con garantía). Carga de 3 cuentas B2B y 8 contactos maestros (UTF-8) con columnas personalizadas **Nivel PixelPoints** (*Bronce, Plata, Leyenda*) y **Saldo PixelPoints**. | Problema 1 |
| **Bloque 3** | **Casos y Clasificación:** Árbol de temas de 3 niveles (8 ramas). Orígenes *WhatsApp* y *Redes sociales*. Razones de espera (*Esperando al cliente, fabricante, almacén*). Fusión de casos duplicados y cierre con tiempo facturable. | Problemas 1 y 2 |
| **Bloque 4** | **Incidencias Masivas:** Modelo de caso primario (*Incidencia transporte lanzamiento*) y 6 secundarios con herencia de columnas, cierre en cascada y plantilla de notificación. | Problema 5 |
| **Bloque 5** | **Colas y Email-to-Case:** 5 colas operativas y reglas de creación/actualización automática para los buzones `atencion@` y `tecnico@`. Plantillas corporativas y firma. | Problemas 1 y 3 |
| **Bloque 6** | **Derechos, SLA y Calendarios:** Calendario laboral L–S 9:00–21:00 h con festivos nacionales 2026–2027. 3 derechos (*Estándar, Leyenda, Contrato empresa*) y **SLA PixelPlay** con 8 elementos y pausa automática. | Problemas 4 y 9 |
| **Bloque 7** | **Base de Conocimiento:** 6 artículos clave publicados bajo el ciclo *Borrador → Revisión (Supervisión) → Publicado*, integrados en el formulario de caso con filtro por tema. | Problemas 6 y 8 |
| **Bloque 8** | **Modelo de Datos Personalizado:** Tablas `ppg_solicitudrma` (columna calculada *Días desde la compra* y resumen *Número de RMA del contacto*) y `ppg_codigodigital` (estados y código sustituto), integradas como subcuadrículas y formularios rápidos. | Problemas 6 y 7 |
| **Bloque 9** | **Procesos de Negocio:** 2 BPF ramificados (*Devolución y garantía* y *Reclamación formal*), reglas de negocio en formulario y 3 flujos en Power Automate. | Problemas 6, 7 y 9 |
| **Bloque 10** | **Omnicanal, Enrutamiento y Medición:** Enrutamiento unificado con *Priority Score* para clientes Leyenda y habilidades (*Consolas, Digital, B2B*). Chat web con formulario previo, encuestas de **Customer Voice** y panel ejecutivo de Supervisión (5 KPI). | Problemas 1, 3, 5 y 11 |

## ⏱️ Acuerdos de Nivel de Servicio (SLA)

Configurados sobre el calendario operativo de **PixelPlay** (Lunes a Sábado de 9:00 a 21:00 h, festivos 2026–2027 incluidos) con pausa automática en estado *«Esperando al cliente»*:

| Tipo de Cliente / Caso | Primera Respuesta | Resolución | Aviso Previo | Acción Automática |
| :--- | :--- | :--- | :--- | :--- |
| **Contrato empresa (B2B)** | 4 h laborables | 2 días laborables | 50 % | Aviso correo + Escalado a Supervisión |
| **Cliente Leyenda** | 8 h laborables | 3 días laborables | 75 % | Aviso correo + Escalado a Supervisión |
| **Reclamación formal** | 48 h | 30 días naturales | 20 días naturales | Aviso correo + Escalado a Supervisión |
| **Estándar** | 24 h laborables | 5 días laborables | 75 % | Aviso correo + Escalado a Supervisión |

> **Nota de validación:** Para verificar el disparo real de los temporizadores y los flujos de aviso/incumplimiento sin esperar días, se probaron temporalmente umbrales de 1 y 2 minutos dentro del horario hábil antes de restaurar los valores definitivos.

## ⚡ Automatizaciones y Flujos (Power Automate)

* **Sustituir código defectuoso:** Al marcar un código digital como *Defectuoso* (`894310002`), busca un código *Activo* de la misma plataforma y región, lo vincula como sustituto, lo marca como *Repuesto* y notifica al cliente por correo.
* **Aviso y vencimiento de SLA:** Envía correo de alerta al supervisor al alcanzar *Near Non Compliance* y reasigna el caso a la cola **Supervisión** al entrar en *Noncompliant*.
* **Seguimiento RMA a los 10 días:** Crea una tarea automática para el agente cuando una solicitud lleva 10 días en la etapa *Envío a fabricante*.
* **Compensación PixelPoints:** Suma automáticamente **+50 PixelPoints** al resolver un caso de un cliente *Plata* o *Leyenda* que haya sufrido incumplimiento de SLA.
* **Prioridad alta para Leyenda:** Lee el nivel del contacto asociado y establece la prioridad del caso en *Alta*.

## 🧪 Casos de Prueba de Demostración

1. **Lucía Ferrer (Leyenda):** Escribe a `atencion@` por su reserva no recibida → el caso se crea automáticamente con prioridad *Alta*, se vincula al caso primario de incidencia de transporte y muestra su SLA de 8 h.
2. **Marcos Ibáñez (Bronce):** Abre un chat web por un código digital que no funciona → el agente consulta el artículo de regiones, marca el código como *Defectuoso* y el cliente recibe automáticamente el código sustituto por correo.
3. **Ana Beltrán (Plata):** Entrega su mando averiado en tienda → se abre una *Solicitud RMA*, el BPF avanza por la rama *Envío a fabricante* y al cerrarse se dispara la encuesta de Customer Voice.

## 💡 Respuesta a la Pregunta de Reflexión

> **¿Cómo priorizar siempre a los clientes Leyenda en el próximo lanzamiento, qué riesgo implica y cómo se mide?**

* **Estrategia combinada:** Derecho *Leyenda* sin límite de casos + SLA específico (8 h / 3 días) sobre calendario ampliable + flujo de Power Automate para fijar prioridad *Alta* + *Work classification* en enrutamiento unificado con **Priority Score = 10** combinado con habilidades y capacidad.
* **Riesgos:** Degradación del servicio para clientes *Estándar* y *Plata*, posible incumplimiento de contratos **B2B** (4 h de primera respuesta), retraso en **Hojas de Reclamaciones** con plazo legal (30 días naturales) y saturación de la cola de **Supervisión**.
* **Medición en el Panel:** Seguimiento continuo mediante los 5 KPI (casos abiertos por cola, casos por tema, SLA incumplidos segmentados por perfil, volumen por canal y satisfacción media de Customer Voice comparando *Leyenda* frente al resto).

## 📁 Estructura del Repositorio

```text
├── docs/                          # Memoria técnica y diagramas (BPF y árbol de temas)
├── presentaciones/                # Presentación ejecutiva (Bloques 1 a 10 en Century Gothic)
├── solucion/                      # Solución exportada PixelPlayService.zip (No administrada)
└── README.md                      # Documentación principal del proyecto
```

## 👥 Créditos y Equipo

Este proyecto de implantación de **Dynamics 365 Customer Service — PixelPlay Games** ha sido diseñado, configurado y documentado por:

* **[Camilo García Rey]** — 
* **[Maria Jesús Álvarez Vilca ]** 
* **[Borja Miguel Salas Najarro]** 