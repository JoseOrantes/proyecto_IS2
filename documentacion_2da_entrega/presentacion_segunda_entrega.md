## Slide 1: Portada

**Universidad Da Vinci de Guatemala**
Facultad de Ingeniería, Industria y Tecnología
Ingeniería de Software II

**CRM AutoVentas GT, S. A.: Segunda entrega (Puntos 9 al 15)**

![Concesionaria al amanecer](imagenes_genericas/s01_portada_concesionaria.png)

**Figura 1.** *Concesionaria al amanecer*

Docente: Ing. Raúl Hernández Reyna

Integrantes:
- Antony David Sequen Monroy (202300922)
- Pedro Andrés Pereda Arriola (202404706)
- José Armando Orantes Bolaños (202407391)

---

## Slide 2: Agenda

![Ruta de trabajo](imagenes_genericas/s02_agenda_ruta.png)

**Figura 2.** *Ruta de trabajo del proyecto*

1. Problema y alcance
2. Gestión de riesgos
3. Triple restricción y gestión de cambios
4. Uso de IA y registro de prompts
5. Arquitectura y seguridad
6. Demostración del MVP
7. Calidad, pruebas y lecciones aprendidas

---

## Slide 3: Problema de AutoVentas GT

![Documentos dispersos](imagenes_genericas/s03_problema_documentos.png)

**Figura 3.** *Información dispersa en documentos y hojas de cálculo*

- Clientes e inventario en hojas de cálculo y documentos separados.
- Pérdida de oportunidades y datos duplicados.
- Sin seguimiento desde el prospecto hasta la venta.

**Solución:** un CRM con clientes, prospectos, catálogo de vehículos, cotizaciones, usuarios y reportes.

---

## Slide 4: Gestión de riesgos

![Alerta de riesgo](imagenes_genericas/s04_riesgos.png)

**Figura 4.** *Alerta de riesgo en el proyecto*

| Riesgo | Criticidad | Mitigación |
|--------|:----------:|------------|
| R-10: código generado por IA con errores | 9 | Revisión humana y verificación en ejecución |
| R-05: disponibilidad irregular del equipo | 6 | Asignación por integrante y reuniones semanales |
| R-09: cambios de alcance | 6 | Proceso formal de cambios |
| R-12: envío de datos sensibles a la IA | 6 | Solo datos ficticios |

- R-10 se materializó: un error de sintaxis en prospectos impidió cargar la página.

---

## Slide 5: Triple restricción y gestión de cambios

![Balance del proyecto](imagenes_genericas/s05_triple_restriccion.png)

**Figura 5.** *Equilibrio entre alcance, tiempo y costo*

- **Alcance:** 15 HU, 61 SP. MVP con 9 HU Must.
- **Tiempo:** 16 semanas, 8 sprints de 2 semanas.
- **Costo:** 384 HH, con 38 HH de contingencia.

**Proceso de cambios:** solicitud, evaluación, aprobación, implementación y cierre.

**Cambios aprobados en la segunda entrega:**
- Eliminar solo para Admin, con confirmación.
- Bootstrap 5 y modales modernos.
- CRUD completo en todos los módulos.
- Sesión que vence tras 5 minutos de inactividad.
- Respuestas HTTP estándar.
- Imagen de fondo para el login.

---

## Slide 6: Uso de la IA y registro de prompts

![Desarrollo asistido por IA](imagenes_genericas/s06_ia.png)

**Figura 6.** *Desarrollo asistido por inteligencia artificial*

- La IA generó código, vistas, documentación e imágenes.
- Las propuestas se revisan y se verifica su resultado.
- Errores detectados y corregidos quedaron en el registro de prompts.

**Ejemplo real:** un cambio en las vistas introdujo un error de sintaxis. Se corrigió y el caso quedó documentado.

**Error documental D-04:** una descripción asistida por IA afirmó que se calculaba IVA sin verificar el código. Se corrigió la documentación.

**Límite:** la IA puede proponer rutas o comandos que no existen. El equipo los comprueba en su equipo.

---

## Slide 7: Arquitectura

![Arquitectura en capas](imagenes_genericas/s07_arquitectura.png)

**Figura 7.** *Arquitectura en capas: frontend, API y base de datos*

- **Frontend:** PHP con Bootstrap 5 local. Estilos en `css/` y scripts en `js/`.
- **Backend:** Node.js con Express. Capas de rutas, controladores, servicios y repositorios.
- **Base de datos:** MariaDB.
- **Comunicación:** API REST en JSON.

El frontend no consulta la base de datos. Todo acceso pasa por la API.

---

## Slide 8: Seguridad

![Protección de acceso](imagenes_genericas/s08_seguridad.png)

**Figura 8.** *Protección de acceso y control de sesión*

- Contraseñas con **bcrypt** (12 rondas).
- **CORS** restringido por variable de entorno.
- Roles con `authenticate` y `authorize`.
- **Sesión** que vence tras 5 minutos de inactividad.
- Respuestas de error estándar (400 a 503) sin detalles internos.
- Control de acceso: eliminar y editar solo para Admin.
- Módulo de usuarios solo para Admin: la pestaña se oculta y la URL directa no da acceso a otros roles.

---

## Slide 9: Demostración: inicio de sesión

![Pantalla de inicio de sesión](capturas/00_login.png)

**Figura 9.** *Pantalla de inicio de sesión del CRM*

*Nota.* Captura del entorno local, 2 de diciembre de 2026.

*Pantalla de acceso; la demostración capturada utiliza la cuenta Admin.*

---

## Slide 10: Demostración: dashboard

![Dashboard](capturas/01_dashboard.png)

**Figura 10.** *Dashboard del CRM*

*Nota.* Captura del entorno local con la cuenta Admin, 2 de diciembre de 2026.

*El ejemplo muestra ocho prospectos y el monto de las cotizaciones aprobadas.*

---

## Slide 11: Demostración: clientes y prospectos

![Clientes](capturas/02_clientes.png)

**Figura 11.** *Módulo de clientes*

*Nota.* Captura del entorno local con la cuenta Admin y datos ficticios, 2 de diciembre de 2026.

![Prospectos](capturas/03_prospectos.png)

**Figura 12.** *Módulo de prospectos*

*Nota.* Captura del entorno local con la cuenta Admin y datos ficticios, 2 de diciembre de 2026.

*Alta, edición y eliminación (solo Admin) con confirmación.*

---

## Slide 12: Demostración: catálogo y cotizaciones

![Vehículos](capturas/04_vehiculos.png)

**Figura 13.** *Catálogo de vehículos*

*Nota.* Captura del entorno local con la cuenta Admin y datos ficticios, 2 de diciembre de 2026.

![Cotizaciones](capturas/05_cotizaciones.png)

**Figura 14.** *Módulo de cotizaciones*

*Nota.* Captura del entorno local con la cuenta Admin y datos ficticios, 2 de diciembre de 2026.

*La lista muestra cotizaciones pendientes y aprobadas y las acciones disponibles para Admin.*

**Cálculo:** precio de lista menos descuento. No se calcula ni añade IVA por separado; está pendiente confirmar si el precio ya lo incluye.

---

## Slide 13: Catálogo de vehículos

| Imagen | Tipo |
|--------|------|
| ![Carro](imagenes_vehiculos/1_carro.png) | Carro |
| ![Pickup](imagenes_vehiculos/2_pickup.png) | Pickup |
| ![Camión](imagenes_vehiculos/3_camion_estilo_hino.png) | Camión |
| ![Minivan](imagenes_vehiculos/4_minivan.png) | Minivan |
| ![Coupé](imagenes_vehiculos/5_coupe.png) | Coupé |

**Figura 15.** *Tipos de vehículo del catálogo: carro, pickup, camión, minivan y coupé*

*Nota.* Imágenes ilustrativas generadas con IA.

---

## Slide 14: Demostración: usuarios y roles

![Usuarios](capturas/06_usuarios.png)

**Figura 16.** *Módulo de usuarios y roles*

*Nota.* Captura del entorno local con la cuenta Admin, 2 de diciembre de 2026. El módulo es solo para Admin: alta, edición, desactivación y eliminación. Un Gerente o Vendedor que escriba la URL `?page=usuarios` no accede a él.

---

## Slide 15: Calidad y pruebas

![Revisión de requisitos](imagenes_genericas/s15_calidad.png)

**Figura 17.** *Revisión de requisitos y pruebas*

- Pruebas funcionales de la API con cURL. Todas aprobadas.
- Restricción por rol verificada con respuesta 403.
- Prueba de interfaz: alta, consulta y eliminación de un cliente de prueba.
- **Pendiente:** pruebas automatizadas (cobertura 0%), prueba de vencimiento de sesión, ESLint y PHPStan/PHP_CodeSniffer.

*Nota.* Pruebas realizadas en el entorno local.

---

## Slide 16: Análisis con SonarQube: proceso

![Consola del escáner](capturas_sonarqube/03_consola_scanner.png)

**Figura 18.** *Consola del escáner de SonarQube con análisis exitoso*

- Servidor SonarQube Community en Docker, puerto 9000, con el proyecto `autoventas-gt`.
- Escáner `sonar-scanner-cli` sobre `back_end/src`, `back_end/scripts` y `front_end`.
- Se excluyeron `node_modules` y la librería Bootstrap, que no es código propio del equipo.
- Resultado: análisis exitoso en 13.5 s y Quality Gate aprobado.

*Nota.* Salida real del escáner. Se omitieron el token y las credenciales.

---

## Slide 17: Análisis con SonarQube: resultados

| Resumen del proyecto | Lista de hallazgos |
|----------------------|--------------------|
| ![Resumen](capturas_sonarqube/01_sonarqube_dashboard.png) | ![Hallazgos](capturas_sonarqube/02_sonarqube_issues.png) |

**Figura 19.** *Resumen del proyecto (izquierda) y lista de hallazgos (derecha) en SonarQube*

- **Resultado:** 1,849 líneas; 0 bugs; 0 hotspots de seguridad; duplicación 0 %; cobertura 0 %.
- **Vulnerabilidad (1):** cookie sin flag `secure` en `front_end/db/db.php`. Solo aplica con HTTPS, por diseño.
- **Code smells (17):** 16 `switch` sin `break` en `front_end/index.php`, sin caída real porque `notificar()` redirige y termina; y 1 expresión regular en `usuarios.service.js` (línea 7).
- **Fiabilidad:** A en la vista clásica (0 bugs); C en la vista de calidad de software por el issue de la expresión regular.

---

## Slide 18: Lecciones aprendidas

![Lista de verificación](imagenes_genericas/s16_lecciones.png)

**Figura 20.** *Lista de verificación de lecciones aprendidas*

**Qué funcionó:** capas separadas, pruebas directas de la API y configuración por variables de entorno.

**Qué no funcionó:** errores de sintaxis de la IA y una afirmación documental incorrecta sobre el IVA, no detectada inicialmente.

**Próximos pasos:** pruebas automatizadas, corregir los hallazgos de SonarQube, ejecutar ESLint y PHPStan/PHP_CodeSniffer, y entrega final.

---

## Slide 19: Cierre

![Concesionaria nocturna](imagenes_genericas/s17_cierre_concesionaria.png)

**Figura 21.** *Concesionaria de noche con vehículos*

Gracias.

Preguntas y comentarios.

Repositorio: https://github.com/JoseOrantes/proyecto_IS2. Código fuente: `codigo_fuente_segunda_entrega.zip`.

---

## Anexo: abreviaturas y términos

| Abreviatura | Significado |
|-------------|-------------|
| R-01 a R-13 | Identificadores de los riesgos del proyecto; se detallan en la tabla siguiente. |
| HU | Historia de usuario; identificada como HU-01 a HU-15. |
| SP | Story Points o puntos de historia: estimación relativa del esfuerzo de una historia. |
| HH | Horas-hombre: horas de trabajo de una persona. |
| MVP | Producto mínimo viable: versión con las funcionalidades indispensables. |
| IA | Inteligencia artificial. |
| CRM | Gestión de relaciones con clientes. |
| API | Interfaz de programación de aplicaciones. |
| REST | Estilo de arquitectura para servicios web. |
| JSON | Formato de intercambio de datos. |
| HTTP | Protocolo de transferencia de hipertexto. |
| CORS | Mecanismo que controla solicitudes entre distintos orígenes. |
| CRUD | Crear, consultar, actualizar y eliminar registros. |
| PHP | Lenguaje utilizado para el frontend. |
| NIT | Número de Identificación Tributaria. |
| DPI | Documento Personal de Identificación. |
| Must / Should / Could / Won't | Prioridades MoSCoW: indispensable, importante, deseable y excluida de la versión actual, respectivamente. |

---

## Anexo: registro de riesgos

| ID | Riesgo | Criticidad |
|----|--------|:----------:|
| R-01 | Extensión cURL de PHP no instalada. | 6 |
| R-02 | Exposición de credenciales o secretos. | 3 |
| R-03 | Conflicto de puertos. | 3 |
| R-04 | Diferencias de configuración entre entornos. | 4 |
| R-05 | Disponibilidad irregular del equipo. | 6 |
| R-06 | Diferencias de experiencia en Node.js y PHP. | 4 |
| R-07 | Subestimación del esfuerzo de historias grandes. | 4 |
| R-08 | Errores en el cálculo de cotizaciones. | 3 |
| R-09 | Cambios de alcance durante el desarrollo. | 6 |
| R-10 | Errores o supuestos incorrectos en código generado por IA. | 9 |
| R-11 | Dependencia excesiva de la IA. | 4 |
| R-12 | Envío de datos sensibles a herramientas de IA. | 6 |
| R-13 | Imágenes de vehículos que no representan fielmente los modelos. | 2 |

La criticidad es probabilidad × impacto. Fuente: sección 9 de la segunda entrega.

---

## Anexo: historias de usuario

| ID | Historia |
|----|----------|
| HU-01 | Registrar cliente. |
| HU-02 | Buscar y consultar clientes. |
| HU-03 | Historial de llamadas y visitas. |
| HU-04 | Registrar prospecto. |
| HU-05 | Asignar prospecto a vendedor. |
| HU-06 | Mover prospecto entre etapas. |
| HU-07 | Convertir prospecto en cliente. |
| HU-08 | Registrar vehículos en catálogo. |
| HU-09 | Consultar catálogo con filtros. |
| HU-10 | Crear cotización. |
| HU-11 | Generar PDF de cotización. |
| HU-12 | Reporte de embudo. |
| HU-13 | Reporte de ventas por vendedor. |
| HU-14 | Crear usuarios y asignar roles. |
| HU-15 | Exportar reportes a Excel. |

Fuente: sección 13 de la segunda entrega.
