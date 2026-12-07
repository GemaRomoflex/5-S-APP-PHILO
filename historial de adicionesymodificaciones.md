# 📚 Historial de Adiciones y Modificaciones (Dashboard 5S)

> **⚠️ REGLA ESTRICTA PARA ASISTENTES IA (LLMs):**
> Este documento funciona como el mapa arquitectónico principal del proyecto. Tienes la obligación de leer estas reglas antes de modificar el código. Además:
> 1. **CADA VEZ que realices una adición o modificación significativa en la aplicación, debes documentarla al final de este archivo** para mantener el contexto histórico actualizado y ahorrar tokens en futuras iteraciones.
> 2. **OBLIGATORIO SUBIR A GITHUB AL TERMINAR:** Al concluir cualquier cambio, corrección o funcionalidad, es mandato obligatorio realizar commit y subir los cambios a GitHub (`git push origin main`) antes de finalizar la interacción.
> 3. **PROHIBICIÓN ESTRICTA DE DATOS DE PRUEBA O DEMO:** La base de datos (Supabase) contiene información real y operativa de producción. Queda terminantemente prohibido inyectar o cargar registros de prueba/demo (ej. `ACT-*`, `AUD-*`, o invocar `loadDemoData()`) ya que alteran directamente los métricos reales.

---

## 🏛️ REGLAS ARQUITECTÓNICAS Y RESTRICCIONES CLAVE

### 1. La Base de Datos (Supabase) es Inflexible
La estructura original de la tabla `actions` en Supabase no puede ser alterada. **No intentes agregar nuevas columnas** (ej. `evidence_url`, `shift`, `source`). Si lo haces, Supabase rechazará la inserción y crasheará la app por error de "schema cache".

### 2. Esteganografía de Datos (Camuflaje en `comments`)
Dado que no podemos agregar columnas a Supabase, **cualquier metadato adicional** (múltiples fotografías, turno, etc.) debe inyectarse como texto plano al final de la columna oficial `comments`.
*   **Guardado:** Utiliza etiquetas únicas como `\nEVIDENCE:url1|url2` o `\nTURNO:2` pegadas al string del comentario.
*   **Lectura/Renderizado:** Cuando el frontend lea de Supabase, debe extraer esas etiquetas usando expresiones regulares (Regex), utilizarlas (ej. para pintar imágenes en HTML) y **borrarlas** de la variable temporal para que el usuario solo vea el texto limpio en la pantalla y en los reportes.

### 3. Identificación del Origen de los Datos (Sin columnas inventadas)
Para distinguir qué módulo generó una acción, no uses variables inexistentes como `item.source`. En su lugar, usa la columna oficial `department`:
*   Si es Gemba, usa `department: 'Gemba'`.
*   Si es Cruzada, usa `department: 'Cross Audit'`.
*   Si es Oficial, usa cualquier otro departamento corporativo.
*   *Nota: Todas las validaciones de filtros globales y reportes en JS deben basarse en `item.department`.*

### 4. Modelo de Seguridad (RBAC)
Todo el control de vistas está centralizado en la función `applyRBAC()`.
*   Cualquier botón u opción administrativa (como "Gestionar Owners" o "Editar Layout") debe tener la clase `hidden` o `display: none;` por defecto en el HTML.
*   Es tarea exclusiva de `applyRBAC()` evaluar si el `window.currentUserRole` es un Administrador y solo entonces revelar (`display: block`) los elementos protegidos. Los roles básicos son `Auditor` y `Auditor Cruzado`.

### 5. Sincronización Obligatoria con GitHub
Todo cambio, mejora o corrección debe ser commiteado y subido al repositorio remoto de GitHub (`git push origin main`) una vez finalizado y probado. No dejar trabajo local pendiente de sincronización.

### 6. Prohibición Absoluta de Datos de Prueba / Demo
La base de datos (Supabase) almacena exclusivamente métricas, hallazgos y auditorías reales de las líneas operativas. Está terminantemente prohibido ejecutar, invocar o reactivar funciones de inserción de datos de prueba (como `loadDemoData()`, registros `ACT-*`, `AUD-*` o similares), así como reincorporar botones o disparadores demo en la interfaz. Toda prueba de desarrollo debe limitarse a la inspección de datos existentes o mocks locales en memoria sin persistencia remota.

---

## 🛠️ HISTORIAL DE MODIFICACIONES

### [Julio 2026] - Módulo "Gemba Walks"
*   **Formulario Dedicado:** Se creó un formulario paralelo para registrar recorridos Gemba (Turno, Múltiples Áreas, Hallazgos múltiples, Nivel de Prioridad SLA).
*   **Cuadro de Mensaje Personalizable:** Se inyectó un `<textarea>` en la UI antes del botón de envío, lo que permite al auditor redactar o editar un mensaje ejecutivo y profesional antes de que se genere el reporte PDF.
*   **Reportes Automáticos Estéticos (PNG):** Se integró `html2canvas` para imprimir reportes de 1400px de ancho. Los reportes utilizan la imagen institucional `plantilla de comunicados.png` como cabecera (banner) y acomodan perfectamente las fotos (que extraen de los `comments`).

### [Julio 2026] - Panel Administrativo de Owners
*   **Modal Seguro:** Se desarrolló un panel flotante de "Gestión de Owners" conectado directamente a la tabla `owners_directory` en Supabase.
*   **CRUD Directo:** Permite al administrador consultar, agregar, editar y eliminar responsables y departamentos.
*   **Seguridad:** El botón para acceder a este panel está oculto por defecto y solo el sistema RBAC lo libera para Administradores.

### [Julio 2026] - Auditoría Cruzada (Fixes de Estabilidad)
*   **Refactorización de Evidencias:** Se purgó el código que intentaba guardar e invocar la columna fantasma `evidence_url`. Ahora el renderizado cruzado también extrae las fotografías secretas desde el interior de los `comments`.

### [Agosto 2026] - Auditoría Cruzada (Ajuste de Interface / UI)
*   **Ocultar Encabezado Superior:** Se removió la visibilidad de la barra de encabezado superior (`main-header`) en la vista de Auditorías Cruzadas (`switchTab('audits')`) para eliminar los botones "Descargar Plantilla CSV" y "Cargar Datos Demo" de esta sección, manteniendo limpia la UI sin alterar el funcionamiento interno ni la lógica de carga de datos en las demás secciones.

### [Septiembre 2026] - Depuración de Datos de Prueba (L10 y L18)
*   **Limpieza en Base de Datos (Supabase):** Se eliminaron los 5 registros de prueba residuales correspondientes a las áreas inexistentes `L10` (acciones `ACT-101`, `ACT-102`, `ACT-103`) y `L18` (`ACT-115`, `ACT-116`) en la tabla `actions`, los cuales afectaban los indicadores y gráficas reales del dashboard.
*   **Corrección en Datos Demo y Plantilla CSV:** Se actualizaron las funciones `loadDemoData()` y `downloadSampleCSV()` en `index.html` para sustituir las áreas de ejemplo `L10` y `L18` por áreas reales operativas (`L11 TOP` y `L14 TOP`), evitando la reinyección accidental de áreas fantasma en la base de datos.

### [Septiembre 2026] - Modo TV: Panel Fijo de Aviso RH en Diapositiva 2
*   **Eliminación de Popup Modal Bloqueante:** Se retiró el modal emergente `#tv-disclaimer-modal` (que requería interacción o se cerraba por temporizador, tapando la información de fondo).
*   **Diseño Fijo a Dos Columnas:** En la Diapositiva 2 (`#tv-slide-top10`), la lista/gráfica del Top 10 se ajustó a la izquierda, mientras que a la derecha se integró un panel fijo estético en color rojo neón (`.tv-notice-panel`) con los letreros oficiales de RH, optimizado para pantallas desatendidas 24/7.

### [Septiembre 2026] - Modo TV: Rediseño Visual de Avisos RH y Paridad de Gráfica de Antigüedad
*   **Avisos RH Ultra-Visuales y Tipografía Gigante (Diapositiva 2):** Se simplificó y depuró el contenido del panel lateral derecho para maximizar su legibilidad en televisores sin texto pequeño:
    *   **Aviso Rojo de Salida Anticipada:** Tarjeta de advertencia en rojo (`.tv-notice-callout`) con icono ⚠️ destacando que cualquier salida antes de tiempo se realiza *ÚNICAMENTE* con acompañamiento del supervisor inmediato.
    *   **Inclusión de Restricción Médica:** Tarjeta informativa azul neón (`.tv-notice-medical`) con icono 🩺 estipulando que el personal con restricción médica vigente también cuenta con el beneficio de salida 5 minutos antes presentando su documento.
    *   **Comparador Visual de Horarios:** Bloques visuales lado a lado con relojes digitales gigantes comparando la **Salida 5 min antes** (en verde neón para Top 4 + Restricción Médica) frente a la **Salida Normal** (horario habitual de turno).
*   **Paridad de Gráfica de Antigüedad de Acciones (Diapositiva 1):** Se unificó `renderTvChartAgingOverdue()` en `index.html` para invocar la misma lógica `getStackedAgingData(arrOverdue, agingOverdueGroupBy)` del dashboard principal, restaurando las barras apiladas por departamento clasificadas en rangos (`0-7 días`, `8-14 días`, `15-30 días`, `+30 días`).

### [Septiembre 2026] - Modo TV: Exclusión de Áreas Comunes y Edificios Externos en Tops
*   **Filtro de Áreas Inelegibles (`isTvExcludedArea`):** Se creó una función de filtrado para omitir áreas que no cuentan con personal asignado en la nave o cuyo personal checa su salida en otros edificios, evitando que aparezcan en los rankings de incentivos de RH y tops de TV.
*   **Áreas Excluidas:** `RMA GLP`, `RMA VLP`, `LOBBY`, `MONITORES`, `OFFICES` (y variantes de oficina), `TEST ROOM 2`, `MOONSHINE`, `ENTRADA`, `PERIFERIAS`, `RECICLAJE`, `PASILLO SMKT-SMT`, `PASILLO PACK-WAREHOUSE`.
*   **Alcance:**
    *   **Diapositiva 2 (Top 10 Mejores Áreas):** Los incentivos de salida 5 minutos antes para los primeros 4 puestos ahora se asignan estrictamente a líneas de producción y áreas operativas con personal local (`TOOL ROOM`, `L11 BOTTOM`, `L14 BOTTOM`, `L12 BOTTOM`, etc.).
    *   **Diapositiva 1 (Top 10 Peores Áreas):** Depuración de la gráfica de desempeño, sustituyendo áreas comunes (como `MONITORES`) por áreas productivas reales.

### [Septiembre 2026] - Calificaciones 0 y 4 en Promedios y Acciones Correctivas
*   **Inclusión de Calificación 0 en Promedios (Escala 0-5):**
    *   Se actualizó la lógica matemática en `getAuditScores()`, `calculateKPIs()`, `calculateGlobalMetrics()`, vista de Mapa/Layout y los generadores de reportes ejecutivos para que la calificación `0` (incumplimiento total) sea tomada en cuenta en los promedios como 0 puntos (0%), afectando proporcionalmente la calificación del área.
    *   Se mantiene el valor `-1` como el único identificador para preguntas *"No Aplica"* (N/A) que quedan descartadas del cálculo.
*   **Tratamiento de Calificación 4 como Aprobatoria:**
    *   Se formalizó en `isValidAction()` y filtros de acciones que las calificaciones `4` y `5` se consideran conformes/aprobadas y no generan tickets ni acciones correctivas (no admiten fotos ni owner), pero **sí se incluyen y ponderan en los promedios y porcentajes del área** (donde un 4 equivale al 80%).
    *   Se permitió que hallazgos con calificación `0` a `3` puedan generar acciones correctivas reales siempre que cuenten con fecha compromiso o responsable asignado.

### [Septiembre 2026] - Eliminación Definitiva de Datos de Prueba y Bloqueo de Carga Demo
*   **Purga Completa en Base de Datos (Supabase):** Se eliminaron de forma permanente y definitiva todos los registros demo residuales (`ACT-101` a `ACT-118` / `AUD-2026-001` a `AUD-2026-007`) de la tabla `actions`, restaurando la pureza de las métricas reales del site.
*   **Retiro del Botón de la UI:** Se eliminó por completo el botón "Cargar Datos Demo" del encabezado principal (`header-actions`) para imposibilitar disparos o clics accidentales.
*   **Neutralización de `loadDemoData()`:** Se desmanteló el cuerpo de la función en `index.html` impidiendo que realice escrituras o llamadas `upsert` a Supabase bajo ninguna circunstancia.
*   **Regla de Arquitectura Permanente:** Se integró formalmente la regla 6 de "Prohibición Absoluta de Datos de Prueba / Demo" en las directrices mandatorias del proyecto.

### [Septiembre 2026] - Modo TV: Actualización de Política de Restricción Médica
*   **Ajuste de Horario de Salida:** Se actualizó el anuncio oficial de Recursos Humanos en la diapositiva 2 (`#tv-slide-top10`) para especificar que el personal con restricción médica vigente puede salir **10 minutos antes** (en lugar de 5 minutos).

### [Octubre 2026] - Exclusión de Áreas No Operativas en Gráficas del Dashboard y Auditorías de Tool Room en Viernes
*   **Exclusión de Áreas Comunes/No Operativas en Dashboard (`isDashboardExcludedArea`):**
    *   Se creó e implementó el filtro `isDashboardExcludedArea()` en `index.html` para omitir las áreas `VISITAS`, `LOBBY`, `MONITORES` y `OFICINAS` (así como sus variantes `visita`, `monitor`, `office`, `offices`) tanto del cálculo de acciones en proceso/vencidas/próximas (`validActions` en `updateDashboard()`) como de las gráficas de desempeño de áreas (`renderChartAreaScores()`).
    *   Se extendió la consistencia a reportes ejecutivos semanales (`renderWeeklyCharts()`) y áreas (`renderAreasCharts()`), así como al filtro de modo TV (`isTvExcludedArea()`).
*   **Restricción de Auditorías de Tool Room a Días Viernes:**
    *   **Alineación en Base de Datos (Supabase):** Se actualizaron todos los registros operativos de `TOOL ROOM` en `calendar_events` para que su programación coincida estrictamente con los días viernes de cada semana durante todo el ciclo (semanas de octubre y noviembre ajustadas a sus respectivos viernes: 09/10, 16/10, 23/10, 30/10, 06/11, 13/11, 27/11).
    *   **Validación Estricta en Drag & Drop (`calDrop`):** Si un auditor intenta arrastrar y soltar un evento de `TOOL ROOM` en un día diferente a viernes, la acción se bloquea automáticamente mostrando un toast de advertencia.
    *   **Validación y UI Dinámica en Modal (`openCalendarModal` y `saveCalendarEvent`):** Se deshabilita y bloquea visualmente la casilla de `TOOL ROOM` si la fecha elegida en el modal no es viernes; asimismo, `saveCalendarEvent()` previene el guardado si se intenta programar en cualquier día que no sea viernes.

### [Octubre 2026] - Integración de Acciones Vencidas Totales en el Reporte Semanal
*   **Función Centralizada de Extracción de Overdue (`getOverdueActionsForReport`):**
    *   Se desacopló y unificó la lógica de filtrado de acciones vencidas (evaluación de estatus, fecha límite respecto al SLA y cálculo de `daysOverdue`) para que tanto el Reporte de Acciones Vencidas como el Reporte Semanal compartan exactamente el mismo criterio y consistencia matemática.
*   **Inclusión de Acciones Vencidas Totales en el Reporte Semanal (`weekly`):**
    *   En `generateVisualReport()`, además de filtrar las auditorías y acciones de la semana seleccionada, se extrae la totalidad de acciones vencidas del site (`overdueData`).
    *   Se actualizó el mensaje ejecutivo (`greetingText`) para reportar la calificación promedio semanal junto con el total acumulado de acciones en estatus overdue (`Total de Acciones Vencidas (Overdue)`).
    *   En `renderWeeklyCharts()`, se integró una tercera tarjeta con la gráfica de barras apiladas por responsable (`chart-weekly-overdue`) que refleja la antigüedad acumulada de las acciones vencidas (`0-7 días`, `8-14 días`, `15-30 días`, `+30 días`) utilizando `getStackedAgingData(overdueData, 'owner')` idéntica a la del reporte de acciones vencidas, o un banner verde si el sitio no cuenta con acciones vencidas.

### [Octubre 2026] - Corrección y Robustez en Generación de Imagen del Reporte Semanal (html2canvas)
*   **Alineación de Ciclo de Vida y Renderizado en `renderWeeklyCharts`:**
    *   Se restauró el patrón síncrono estándar con temporizador interno (`setTimeout(() => { ... }, 100)`) utilizado en las demás funciones de reporte del sistema, eliminando bloqueos de promesas asíncronas que desfasaban el renderizado con respecto al llamado de `html2canvas`.
    *   Se aumentó la ventana de espera para la captura en `generateVisualReport()` a 1000ms para garantizar que las tres gráficas (calificaciones semanales, acciones generadas y acciones vencidas totales) completen su renderizado en el canvas antes de la exportación.
*   **Limpieza Preventiva de Instancias de Chart.js y Aislamiento de Errores:**
    *   Se incorporó la destrucción explícita de gráficas previas (`Chart.getChart(ctx)?.destroy()`) en los tres lienzos (`chart-weekly-scores`, `chart-weekly-actions`, `chart-weekly-overdue`) previniendo excepciones por reutilización de canvas.
    *   Se envolvieron las inicializaciones de cada gráfica y el procesamiento de aging en bloques `try...catch` individuales para que una eventualidad en un lienzo no interrumpa la exportación del reporte visual.
*   **Mejora en Manejo y Mensajería de Errores:**
    *   Se actualizó el bloque de captura de `html2canvas` para reportar en consola y alertar al usuario con el mensaje técnico específico en caso de cualquier excepción del navegador o de seguridad.

### [Octubre 2026] - Reparto Equitativo de Auditorías 5S en Calendario y Tool Room en Viernes
*   **Distribución Equitativa de Carga Semanal (15 / 15 / 15):**
    *   Se rebalancearon las 45 auditorías semanales programadas en la tabla `calendar_events` de Supabase entre los 3 auditores oficiales (`Gema`, `Jose`, `Alisson`).
    *   Anteriormente, la carga estaba desproporcionada (Alisson: 20 auditorías/semana, Jose: 15, Gema: 10).
    *   Con el nuevo reparto, cada auditor tiene asignadas exactamente **15 auditorías semanales** (1/3 de la carga operativa para cada uno).
*   **Balance Diario Equitativo:**
    *   En días con 9 auditorías (lunes, miércoles, jueves): cada persona tiene exactamente **3 auditorías diarias** (3 Gema, 3 Jose, 3 Alisson).
    *   En martes (8 auditorías) y viernes (10 auditorías): la asignación se ajusta (3, 3, 2 y 4, 3, 3 respectivamente) de forma balanceada para que el total semanal se mantenga estrictamente en 15 para cada auditor.
*   **Consistencia de Tool Room en Viernes:**
### [Octubre 2026] - Reemplazo de Control Tower por Critical Repair 4 y Ajuste de Carga (Gema: 14 auditorías/semana)
*   **Baja de Control Tower y Alta de Critical Repair 4:**
    *   **Base de Datos (Supabase):** Se actualizaron todos los registros (12 semanas) en la tabla `calendar_events` sustituyendo la locación inexistente `CONTROL TOWER` por `CRITICAL REPAIR 4`.
    *   **Frontend (`index.html`):**
        *   Se integró `Critical repair 4` al `Sector 1` y se retiró `Control tower` del `Sector 2` en `sectorMapping`.
        *   Se asignó el avatar de personaje `Iggy` a `critical repair 4` en `areaCharacterMap`.
        *   Se eliminó `control tower` de `excludedAreas`.
        *   Se actualizó el mapeo de respaldo `auditorFallbackMap` asociando `CRITICAL REPAIR 4` con auditor Jose.
*   **Ajuste y Rotación Equitativa de Carga (Gema: 14 auditorías/semana):**
    *   **Carga Semanal de Gema:** Se reajustó la programación para que Gema tenga exactamente **14 auditorías semanales** a lo largo de las 12 semanas del ciclo (distribuidas de forma óptima en 3 auditorías diarias y 2 en el día de menor carga de la semana).
    *   **Rotación Balanceada entre Jose y Alisson:** En las semanas regulares de 45 auditorías, Jose y Alisson rotan semanalmente entre 15 y 16 auditorías (ej. semana 1: Alisson 16, Jose 15; semana 2: Jose 16, Alisson 15), manteniendo un acumulado perfectamente equitativo a lo largo del trimestre (185 vs 186 auditorías). En la semana de 44 auditorías, ambos cuentan con exactamente 15 auditorías.
    *   **Preservación de Tool Room en Viernes:** Se mantuvo sin alteración la asignación estricta de `TOOL ROOM` exclusivamente en días viernes en todas las 12 semanas del ciclo.
    *   **Integridad de Datos Históricos:** Se conservó intacto el registro histórico completado (`Assembly|Gema` del 08/09/2026).

### [Octubre 2026] - Eliminación de RMA VLP y Rebalanceo Final de Auditorías
*   **Baja Definitiva de RMA VLP:**
    *   **Base de Datos (Supabase):** Se eliminaron los 12 registros de `RMA VLP` de la tabla `calendar_events` (1 por cada semana del ciclo).
    *   **Frontend (`index.html`):**
        *   Se retiró `Rma vlp` del `Sector 7` en `sectorMapping`.
        *   Se removió el mapeo de `rma vlp` en `areaCharacterMap`, `auditorFallbackMap` y de las listas de exclusión de TV (`isTvExcludedArea`).
*   **Distribución y Balance Semanal Resultante:**
    *   Con la salida de `RMA VLP`, las 11 semanas regulares quedan con 44 auditorías totales:
        *   **Gema:** exactamente **14 auditorías semanales**.
        *   **Jose:** exactamente **15 auditorías semanales**.
        *   **Alisson:** exactamente **15 auditorías semanales**.
    *   La semana 4 (28 de septiembre) cuenta con 43 auditorías totales (Gema: 14, Jose: 14, Alisson: 15).
    *   Se mantiene `TOOL ROOM` exclusivamente los días viernes en las 12 semanas.

### [Octubre 2026] - Módulo Interactivo de Reparto Automático de Auditorías 5S
*   **Botón en la Barra de Herramientas del Calendario:**
    *   Se incorporó el botón `⚡ Auto-Repartir Auditorías` en la cabecera del calendario (`#view-calendar`) para permitir la generación y programación autónoma de semanas completas sin intervención manual.
*   **Modal Interactivo de Configuración (`#auto-scheduler-modal`):**
    *   **Selector Inteligente de Semanas:** Permite seleccionar cualquier fecha (alineándola al lunes correspondiente), navegar con botones `◀ Anterior` / `Siguiente ▶` y detectar automáticamente la `⚡ Próxima Semana Vacía`.
    *   **Detección y Manejo de Conflictos:** Analiza en tiempo real si la semana elegida tiene auditorías agendadas o completadas, ofreciendo modos de `Sobrescribir programadas (respetando las completadas)` o `Solo agendar áreas faltantes`.
    *   **Gestión Dinámica de Auditores y Cuotas:** Permite configurar quiénes auditan (Gema, Jose, Alisson, u otros), definir cuotas semanales individuales, o pulsar `⚖️ Balancear Cuotas` para calcular matemáticamente una distribución equitativa (14, 15, 15).
    *   **Restricciones Personalizadas Editables:** Permite añadir, editar y eliminar reglas de asignación por área:
        *   **Día Fijo:** Fijar un área a un día específico (ej. `TOOL ROOM` ➔ `Viernes`).
        *   **Auditor Fijo:** Asignar un auditor obligatorio para un área específica.
        *   **Persistencia Local:** Las reglas se almacenan en `localStorage` (`5s_scheduler_rules`) para conservarse entre sesiones.
    *   **Checklist de Áreas Activas (44 Áreas):** Permite incluir o excluir áreas específicas de la planta con un panel colapsable.
*   **Algoritmo de Distribución y Previsualización Visual:**
    *   Aplica primero las restricciones fijas y áreas ya completadas en la semana.
    *   Reparte las áreas restantes balanceando la carga diaria (ej. 9, 8, 9, 9, 9) y las cuotas semanales de cada auditor.
    *   Ofrece una previsualización interactiva con tarjetas KPI por auditor (cuota asignada vs objetivo) y una grilla semanal con los chips coloreados correspondientes a cada auditor.
*   **Guardado Directo en Base de Datos (Supabase):**
    *   Guarda la programación resultante en la tabla `calendar_events` de Supabase, preservando las auditorías completadas y refrescando el calendario en tiempo real con feedback visual (toasts).

### [Octubre 2026] - Reestructuración de Auditorías 5'S por Sectores, Binas y Rotación Mensual
*   **Transición de Áreas a Sectores (Sectores 1 al 8):**
    *   Se transformó la unidad oficial de programación de auditorías 5'S: en lugar de auditarse individualmente 44 áreas dispersas a lo largo de la semana, ahora se audita formalmente por **Sectores**.
    *   Se formalizó en `sectorMapping` la definición de los 8 sectores, incorporando el `Sector 8` (Entrada, Periferias, Reciclaje, Pasillos).
*   **Distribución Semanal en Binas Rotativas (Días Lunes):**
    *   Todas las auditorías de los sectores operativos se programan y concentran en los días **Lunes**, divididas en 3 binas fijas que **rotan semana tras semana entre las 3 personas** para garantizar que ningún auditor audite repetidamente las mismas zonas:
        *   **Bina A:** `Sector 1` y `Sector 3` *(+ Tool Room en Viernes)*.
        *   **Bina B:** `Sector 2` y `Sector 4`.
        *   **Bina C:** `Sector 5` y `Sector 7`.
    *   **Ciclo de Rotación Semanal:**
        *   *Semana 1:* Alisson ➔ Bina A (1 y 3 + Tool Room) | Jose ➔ Bina B (2 y 4) | Gema ➔ Bina C (5 y 7).
        *   *Semana 2:* Gema ➔ Bina A (1 y 3 + Tool Room) | Alisson ➔ Bina B (2 y 4) | Jose ➔ Bina C (5 y 7).
        *   *Semana 3:* Jose ➔ Bina A (1 y 3 + Tool Room) | Gema ➔ Bina B (2 y 4) | Alisson ➔ Bina C (5 y 7).
        *   *Semana 4 en adelante:* Se repite el ciclo rotativo ordenadamente en todas las semanas.
*   **Auditoría de Tool Room los Viernes:**
    *   `TOOL ROOM` (perteneciente al Sector 1) se audita exclusivamente los **Viernes** por la persona a quien le correspondió la Bina A (Sector 1 y 3) en dicha semana, rotando de la misma forma equitativa.
*   **Auditorías Mensuales Rotativas (Sectores 6 y 8):**
    *   Los sectores de áreas comunes/administrativas y externas (`Sector 6` y `Sector 8`) se auditan exactamente **1 vez al mes** (en el primer lunes de cada mes).
    *   Se diseñó una rotación equitativa mes a mes entre los 3 auditores oficiales:
        *   **Septiembre (07/09):** `Sector 6` ➔ Gema | `Sector 8` ➔ Jose.
        *   **Octubre (05/10):** `Sector 6` ➔ Jose | `Sector 8` ➔ Alisson.
        *   **Noviembre (02/11):** `Sector 6` ➔ Alisson | `Sector 8` ➔ Gema.
*   **Flexibilidad Operativa y Drag & Drop:**
    *   Se preservó y flexibilizó el sistema interactivo de arrastrar y soltar (`calDrop`), permitiendo que cualquier auditor pueda mover y reacomodar libremente su auditoría a cualquier otro día de la semana si sus tiempos operativos lo requieren, con toasts de feedback inmediato.
*   **Actualización de Interfaz y Modal de Calendario:**
    *   En `openCalendarModal`, se reestructuró la selección de áreas/sectores presentando como bloque prioritario los **Sectores 5'S Oficiales** (`Sector 1` al `Sector 8` y `Tool Room`) con detección y auto-selección inteligente del auditor correspondiente.
    *   Se actualizó `cleanLocation` y `auditorFallbackMap` para reconocer y formatear de forma consistente `Sector 1` a `Sector 8` y `Tool Room`.
*   **Alineación Completa en Base de Datos (Supabase):**
    *   Se depuraron los 526 registros obsoletos por área individual en la tabla `calendar_events`.
    *   Se insertaron los nuevos 90 eventos distribuidos con rotación semanal y mensual por Sectores, Binas y Tool Room para las 12 semanas del ciclo (Septiembre a Noviembre 2026).
    *   Se conservó 100% intacto el registro histórico completado (`Assembly|Gema` del 08/09/2026).

### [Octubre 2026] - Actualización del Generador y Modal "Auto-Repartir Auditorías" a Sectores y Binas Rotativas
*   **Reemplazo del Módulo de Autogeneración:**
    *   Se eliminó la distribución por 44 áreas individuales dispersas en los 5 días de la semana.
    *   Se implementó la autogeneración basada en los **Sectores Oficiales (1 al 8) y Tool Room**:
        *   **Binas Semanales en Lunes:** Bina A (Sector 1 y 3), Bina B (Sector 2 y 4), Bina C (Sector 5 y 7).
        *   **Tool Room en Viernes:** Asignado a quien le corresponda la Bina A esa semana.
        *   **Rotación Semanal Automática:** Cálculo dinámico del turno semanal en base al Lunes de la semana seleccionada relativo al inicio de ciclo (`2026-09-07`), rotando equitativamente entre Alisson, Jose y Gema.
        *   **Sectores Mensuales (Sector 6 y 8):** Detección inteligente del primer lunes del mes con activación automática y cálculo de la rotación mensual (ej. Mes % 3).
*   **Rediseño Visual del Modal `#auto-scheduler-modal`:**
    *   Selector de semana con alineación automática a días Lunes y botones de navegación rápida.
    *   Tarjetas visuales por auditor indicando exactamente la bina y sectores que le tocan en la semana seleccionada.
    *   Tarjetas explicativas de las Binas A, B y C con switch para activar/desactivar sectores mensuales.
    *   Checklist colapsable de sectores activos.
    *   Previsualización semanal por columnas de días (Lunes a Viernes) con badges de color por auditor (Gema: Lila, Alisson: Rosa pastel, Jose: Azul).
    *   Guardado seguro en Supabase con opción de reemplazar programadas o rellenar faltantes, preservando siempre auditorías con estado `Completada`.


### [Octubre 2026] - Visibilidad Completa de Nombres en Gráficas Overdue, Gráfica de % de Cierre por Semana y Métrica % Cerradas Post-Overdue
*   **Visibilidad Total de Responsables (Owners) en Dashboard y Reportes PNG:**
    *   Se desactivó el recorte automático de etiquetas de Chart.js (`ticks: { autoSkip: false, maxRotation: 65, minRotation: 45/50 }`) en todas las gráficas de acciones vencidas y por vencer tanto del **Dashboard principal** (`chartDeptOverdue`, `chartAgingOverdue`, `chartUpcomingDue`) como de los **Reportes Visuales PNG** (`renderAgeActionChart`, `renderActionChart`, `renderWeeklyCharts`, `renderAreasCharts`).
    *   Se configuró por defecto la vista agrupada por **Responsable (`owner`)** en las gráficas de Acciones Vencidas del Dashboard (`overdueGroupBy = 'owner'` y `agingOverdueGroupBy = 'owner'`), ordenando de mayor a menor cantidad de acciones vencidas.
    *   Se implementó ajuste dinámico de ancho completo (`grid-column: 1 / -1` mediante `updateOverdueGridLayout()`) cuando las gráficas de Acciones Vencidas están agrupadas por Responsable, y se amplió el lienzo de exportación de reportes PNG (`#hidden-report-container` y `#visual-report`) de `800px` a `1200px` para que los 38+ nombres de responsables se lean con total claridad sin necesidad de pasar el cursor.
*   **Nueva Gráfica: `% de Acciones Cerradas por Semana (Week XX YY%)`:**
    *   Se implementó `computeWeeklyClosureStats()`, `renderChartWeeklyClosure()` en la fila principal del Dashboard y `renderReportWeeklyClosureChart()` en los reportes visuales PNG (Semanal, Mensual, Acciones Vencidas e individual).
    *   Cada barra muestra explícitamente en el eje X y sobre la barra el número de semana y su porcentaje de cierre (ej. `Week 38 60% (3/5)`), permitiendo visualizar la evolución semanal de cierre de extremo a extremo.
*   **Nueva Métrica y Trazabilidad: `% de Acciones Cerradas Post-Overdue`:**
    *   Respetando la Regla 1 de arquitectura (sin alterar columnas de la tabla `actions` en Supabase), se implementó esteganografía automática (`\nLATE_CLOSED:1` en `comments`) al cerrar una acción vencida desde el Editor (`saveActionEdit`) o desde la ingesta CSV (`runUpsert`), ocultando el marcador en la interfaz mediante `getCleanComment()`.
    *   Se creó `isActionClosedLate(item)` que detecta tanto el marcador `\nLATE_CLOSED:1` como el historial existente en base de datos (`status === 'Closed'` vs `'Close'` al día, `closedDate > dueDate` o `isLate`).
    *   Se añadió la nueva tarjeta KPI **`% Cerradas Post-Overdue`** en el Dashboard con desglose interactivo al hacer clic (`openDetailView('closed_late')`), una serie superpuesta en la gráfica semanal y un bloque de resumen ejecutivo en los reportes PNG.

### [Octubre 2026] - Nueva Plantilla de Comunicados (`Plantilladecomunicados.png`), Tipografía Century Gothic y Aumento de Tamaño de Letra
*   **Integración de `Plantilladecomunicados.png`:**
    *   Se configuró la nueva imagen [Plantilladecomunicados.png](file:///C:/Users/gdlgemro/OneDrive%20-%20Flex/Documents/dashboard%202.0/Plantilladecomunicados.png) como fondo oficial en `#visual-report` (para Reporte Diario, Semanal, Mensual, Por Vencer y Acciones Vencidas) así como en los comunicados ejecutivos de Gemba (`generateGembaExecutivePNG` y `generateGembaReport`).
    *   Se ajustó el espaciado superior (`height: 375px`) para respetar íntegramente el encabezado dorado de la nueva plantilla (`SCORE 5'S +1 | PHILO | Guad North B29`).
*   **Tipografía `Century Gothic` y Aumento de Tamaño de Fuente:**
    *   Se reemplazó la fuente anterior (`Segoe UI` / `sans-serif`) por `'Century Gothic', CenturyGothic, AppleGothic, sans-serif` en todo el contenedor `#visual-report`, textos de saludo, títulos, tablas y gráficas de los comunicados.
    *   Se incrementó el tamaño del texto del comunicado de `16px` a `25px`–`27px` (y métricas destacadas a `27px`–`28px`), títulos principales a `64px`/`34px`, encabezados de gráficas a `28px`, y tablas/etiquetas de ejes para máxima legibilidad en correos.

### [Octubre 2026] - Reconstrucción Histórica Semanal con `ActionLogOpenDate` y `ActionLogClose` (Abiertas / Cerradas / Overdue por Semana)
*   **Extracción y Persistencia de Fechas Reales de Apertura y Cierre desde CSV:**
    *   En `mapHeaders()` y `processFile()`, se priorizó `ActionLogOpenDate` como fecha real de apertura de la acción (con respaldo a `ResponseDateTime` para filas sin acción) y se incorporó la lectura de `ActionLogClose` como fecha real de cierre.
    *   Respetando la Regla 1 y 2 (sin alterar columnas de la tabla `actions` en Supabase), la fecha de cierre se almacena por esteganografía mediante la etiqueta `\nCLOSE_DATE:YYYY-MM-DD` (y `\nLATE_CLOSED:1` cuando `ActionLogClose > ActionLogDueDate`), limpiándose de forma transparente en `getCleanComment()`.
    *   Se sincronizaron en Supabase los 710 registros históricos de acciones con sus fechas exactas de `ActionLogOpenDate` y `ActionLogClose` provenientes del historial CSV.
*   **Cálculo de Corte Histórico por Semana (`computeWeeklyClosureStats`):**
    *   En lugar de mostrar 100% en semanas anteriores porque sus acciones se cerraron semanas después, `computeWeeklyClosureStats()` evalúa para cada semana (`weekStart` a `weekEnd`) las acciones que estaban activas en esa semana:
        *   **Abiertas (En Tiempo):** Acciones abiertas que al cierre de esa semana seguían dentro de su fecha compromiso (`dueDate >= weekEnd`).
        *   **Cerradas en la Semana:** Acciones cuya fecha real de cierre (`closeDate`) ocurrió dentro de esa semana (`weekStart <= closeDate <= weekEnd`).
        *   **Overdue (Vencidas):** Acciones que al cierre de esa semana seguían sin cerrarse y ya habían rebasado su fecha compromiso (`dueDate < weekEnd`).
        *   **% de Cierre Semanal:** Porcentaje real de acciones cerradas en esa semana respecto al total de acciones activas en esa semana (`cerradas / (abiertas + cerradas + overdue)`).
*   **Gráfica de Barra Apilada por Semana Estilo Aging (`renderChartWeeklyClosure` y `renderReportWeeklyClosureChart`):**
    *   Tanto en el Dashboard principal como en los Reportes Visuales PNG (Semanal, Mensual y Overdue), cada semana se representa en **una sola barra apilada (`stacked: true`)** con el mismo estilo visual que la gráfica de Aging de Acciones, dividida en 3 segmentos: **Cerradas** (verde), **Abiertas** (azul) y **Overdue** (rojo), mostrando la cantidad centrada en blanco dentro de cada segmento y el `% de Cierre` en la etiqueta de la semana (`Week XX (YY%)`).

### [Octubre 2026] - Corrección y Activación del Generador de Gráficas PNG con Filtro por Departamento
*   **Corrección del Fallo de Bloqueo / Carga Infinita:**
    *   **Causa Raíz:** `generateVisualReport()` intentaba acceder a `document.getElementById('filter-department')`, elemento inexistente en el DOM (el selector real de la tabla es `filter-dept`), provocando una excepción no controlada (`TypeError: Cannot read properties of null (reading 'value')`). Como el botón se ponía en `Generando...` y `disabled = true` al inicio sin bloque `try...catch...finally`, la aplicación se quedaba congelada en modo de carga infinito.
*   **Implementación de `generateChartReport(type, reportDept)`:**
    *   Se desacopló la exportación de las gráficas del DOM interactivo en vivo, eliminando saltos de pestaña molestos (`switchTab`), problemas de responsividad en pantallas pequeñas y la falla con `chartHistoryAreaScores` (que estaba oculta en la vista SPA).
    *   **Filtrado Real por Departamento:** Las 6 modalidades de gráficas del dashboard (`chart_scores`, `chart_weekly_closure`, `chart_dept_overdue`, `chart_aging`, `chart_upcoming`, `chart_history`) ahora filtran efectivamente los datos por el departamento seleccionado en `report-dept-select` (o muestran todos si no se selecciona filtro).
    *   Al filtrar por departamento en las gráficas de vencidas y aging (`chart_dept_overdue` y `chart_aging`), se agrupa automáticamente por **Responsable (`owner`)** para desglosar a los dueños de acción de ese departamento específico.
*   **Lienzo de Alta Definición con Encabezado Institucional:**
    *   Cada gráfica se dibuja en un lienzo temporal de ancho dinámico (`Math.max(1200, labelCount * 65)`) con franja institucional Flex Blue, título completo, nombre del departamento filtrado, fecha de corte y marca oficial *FLEX LEANVIEW 5'S*.
    *   Las barras y etiquetas de ejes (`Century Gothic`) se muestran completas, nítidas y sin recortes.
*   **Manejo Elegante de Casos Cero (0 Acciones Vencidas):**
    *   Si un departamento tiene 0 acciones vencidas o por vencer, en lugar de generar un gráfico vacío o arrojar error, genera una tarjeta oficial con marco verde indicando *¡Excelente! 0 acciones vencidas en el departamento. 100% de cumplimiento con SLA*.
*   **Resiliencia y Recuperación de Estado:**
    *   Se blindó `generateVisualReport()` con control de errores `try...catch` y una función `resetBtn()` garantizada que restaura el botón a `Generar PNG` y lo rehabilita de inmediato en cualquier flujo de éxito o error.

### [Noviembre 2026] - Sección Exclusiva Admin: Áreas Auditadas por Semana (`X/40 Áreas Auditadas`)
*   **Módulo Independiente en la Barra Lateral (Grupo Programa 5'S):**
    *   Se desacopló del Dashboard principal para mantener limpias y prioritarias las gráficas operativas (Calificaciones, Cierre Semanal, Overdue y Próximas a Vencer).
    *   Se creó el nuevo elemento de navegación `📅 Áreas por Semana` (`#nav-weekly-audits`) dentro del grupo `Programa 5'S` de la sidebar.
*   **Seguridad y Modelo RBAC Estricto (Solo Rol Administrador):**
    *   En `applyRBAC()`, el botón `#nav-weekly-audits` se oculta por defecto y únicamente se revela para usuarios con rol de Administrador.
    *   Los roles `Auditor` y `Auditor Cruzado` no tienen acceso visual ni operativo a este módulo.
*   **Estructura Visual de la Vista (`#view-weekly-audits`):**
    *   **1. Gráfica Principal de Cobertura (`chartWeeklyAuditedCoverage`):** Renderiza en primer plano un gráfico de barras por semana con el total de áreas auditadas (`X/40`), etiquetas de porcentaje directo sobre cada barra y línea punteada roja con la meta del 100% (40 áreas).
    *   **2. Tarjetas de Resumen KPI:** Resumen rápido de la última semana, semana con mayor cobertura histórica y promedio semanal de cobertura.
    *   **3. Desglose Detallado por Semana:** Lista completa de áreas auditadas por cada semana con selector de semana, buscador en tiempo real, chips de áreas interactivos (que abren su detalle ejecutivo y permiten volver con un clic) y visualización de áreas pendientes.
    *   **4. Exportación en Alta Definición:** Botón `📸 Exportar PNG` (`exportWeeklyAuditedAreasPNG`) para compartir el reporte de cobertura.

### [Noviembre 2026] - Rebranding Axiom, Eliminación de Modo Competencia, Randomización de Calendario y Acciones por Auditor
*   **1. Eliminación Definitiva del Modo Competencia:**
    *   Se eliminó por completo el "Modo Competencia" (circuito estilo Mario Kart, pistas de carreras, botones de activación, podio de premiación, sprites de karts y scripts asociados en Modo TV y Dashboard principal).
    *   Se depuraron todas las referencias CSS (`[data-theme="competition"]`, `.racetrack-container`, `.track-lane`, `.progress-trail`, `.podium-container`), variables de estado (`isCompetitionMode`) y funciones (`toggleCompetitionMode()`, `renderCompetitionRace()`).
*   **2. Randomización y Reparto de Auditorías en Calendario con Frecuencia Dinámica:**
    *   En el modal `#auto-scheduler-modal` se introdujo la selección de frecuencia de programación: **Semanales (1 semana)**, **Quincenales (2 semanas)** y **Mensuales (4 semanas / Mes completo)**.
    *   Se implementó la opción de distribución entre **Rotación Oficial Continua** (respetando secuencia histórica) y **Randomizar / Aleatorio** (shuffle balanceado de áreas por semana).
    *   El motor de generación calcula automáticamente los rangos de fechas de inicio a fin para cada semana del periodo seleccionado, renderiza una vista previa interactiva con tarjetas individuales por semana y persiste en lote las asignaciones en Supabase (`events` y `audit_schedules`).
*   **3. Rebranding Axiom (Negro, Gris y Verde Bosque):**
    *   Se migró la identidad corporativa de Flex a Axiom, reemplazando todos los tonos azules (`#005A9C`, `#0070C0`, `#009ADD`, `#0284c7`, `#3b82f6`) por la paleta oficial: **Negro Carbón (`#121212`)**, **Gris Neutro (`#f4f5f7` / `#e5e7eb` / `#6b7280`)** y **Verde Bosque (`#1e5631` / `#2d6a4f`)**.
    *   Se actualizaron las variables CSS raíz (`:root`), tarjetas de indicadores KPI, fondos y barras de progreso del Modo TV, gráficas de Chart.js (promedios, acciones en proceso, áreas evaluadas), cabeceras de reportes visuales de canvas y comunicados.
    *   El auditor Jose en el calendario se actualizó de azul `#0070C0` a verde bosque `#1e5631`.
*   **4. Nueva Sección: "Acciones por Auditor" en Auditorías 5S:**
    *   **Detección y Esteganografía desde CSV:** En `mapHeaders()` y `processFile()`, se implementó la extracción automática del nombre del auditor a partir de la **columna F (índice 5)** o **columna P (índice 15)** (así como encabezados que contengan palabras clave como `Auditor`, `Inspector`, `Audited By`).
    *   Conforme a las Reglas de Arquitectura 1 y 2, el auditor se persiste en Supabase dentro de `comments` mediante la etiqueta esteganográfica `\nAUDITOR:${nombreAuditor}`, limpiándose de forma transparente al visualizarse mediante `getCleanComment()`.
    *   Al cargar desde Supabase en `loadFromSupabase()`, se extrae `item.auditorName` para su uso en memoria.
    *   **Interfaz de Usuario (`#section-actions-by-auditor`):** Ubicada dentro de la vista de Auditorías Cruzadas 5S y accesible directamente desde el nuevo elemento de navegación `👥 Acciones por Auditor` (`#nav-actions-by-auditor`) en la sidebar.
    *   **Funcionalidades:**
        *   Tarjetas separadas por cada auditor con degradado Axiom (negro carbón a verde bosque), avatar e indicadores de métricas individuales (Total de acciones, Abiertas, Vencidas, Cerradas y % de Cierre).
        *   Tablas detalladas con ID de Acción, Área, Hallazgo/Acción limpio, Dueño responsable, Fechas de apertura/compromiso, badge de estatus con colores temáticos y enlace a fotografía de evidencia.
        *   Filtros interactivos en tiempo real por Auditor específico, Estatus (Abiertas, Vencidas, Cerradas) y campo de búsqueda predictiva.

### [Noviembre 2026] - Corrección de Vistas en Blanco (DOM Nesting / `switchTab`) y Asignación de Auditores desde Columnas F y P
*   **1. Corrección de Vistas en Blanco (`Dashboard`, `Actions Editor`, `Áreas` y `Gemba`):**
    *   **Causa Raíz de Estructura DOM:** En `index.html` (líneas 2854-2861), se detectaron y removieron etiquetas de cierre duplicadas (`</button></div></div></div></div>`) dejadas residualmente al cerrar el modal de auto-calendarización. Estas etiquetas cerraban anticipadamente los contenedores estructurales principales (`.dashboard-container`, `.main-content` y `.app-layout`), expulsando del viewport a `#view-areas`, `#view-weekly-audits`, `#view-dashboard`, `#view-actions-editor` y los tres módulos de Gemba (`#view-gemba-dashboard`, `#view-gemba-admin`, `#view-gemba-participant`), provocando que se quedaran completamente en blanco al no heredar el layout ni el flujo de pantalla.
    *   **Reestructuración y Enrutamiento en `switchTab(tabId)`:**
        *   Se corrigió el enrutamiento para que cada pestaña active de forma exclusiva e independiente su propio contenedor de vista y oculte limpiamente los demás.
        *   `dashboard`: activa `#view-dashboard` y `#dashboard-content`, invocando `updateDashboard()`.
        *   `actions`: activa `#view-dashboard` y revela `#view-actions-editor`, ocultando `#dashboard-content` e iniciando `initActionsEditor()`.
        *   `areas`: activa `#view-areas` e invoca `initAreasList()`.
        *   `calendar`: activa únicamente `#view-calendar` e inicia `initCalendar()`, sin acoplar `#view-dashboard`.
        *   `gemba-dashboard`: activa `#view-dashboard` y revela de forma dedicada `#view-gemba-dashboard` (ocultando `#dashboard-content` de 5S), llamando a `initGembaDashboard()`.
        *   `gemba-actions`: activa `#view-actions-editor` en modo `currentAppMode = 'gemba'` e inicia `initActionsEditor()`.
        *   `gemba`: activa `#view-gemba-dashboard`, poblando los selectores con `populateGembaAreasSelect()` e inicializando `initGembaDashboard()`.
        *   `actions-by-auditor` y `audits`: activan de forma limpia `#view-cross-audit` sin acoplar contenedores ajenos.
*   **2. Corrección y Fortalecimiento en Detección de Auditores (Columnas F y P):**
    *   **Corrección en `mapHeaders()`:** Se eliminó la condición errónea `&& map.owner !== 5` que bloqueaba por completo la asignación de la columna F (índice 5) como auditor. Ahora se asigna la columna P (índice 15) o F (índice 5) respetando la directriz explícita del usuario.
    *   **Extracción Robusta en `processFile()`:** Se incorporó la función validadora `isValidPersonName()` para verificar si el contenido de la columna P o F corresponde a un nombre de persona legítimo (descartando números de score, fechas, horas, estatus u omitidos). Si la columna P tiene un nombre válido, se extrae como Auditor; de lo contrario o en archivos de menos columnas, se extrae de la columna F. El auditor se inyecta en `comments` bajo la etiqueta esteganográfica `\nAUDITOR:${auditorVal}` y se persiste en Supabase.
    *   **Correlación y Fallback Inteligente para Acciones Existentes:**
        *   En `loadFromSupabase()`, se pre-cargan los eventos del calendario (`await loadCalendarEvents()`) al iniciar la app.
        *   En `getActionAuditor(item)`, si una acción histórica no tiene la etiqueta `AUDITOR:` en sus comentarios, el sistema correlaciona el área y fecha de apertura de la acción con `calendar_events` para obtener el auditor que realizó la auditoría, o extrae el nombre si el auditor fue cargado en la columna de responsable (`item.owner`).

### [Noviembre 2026] - Calendario con Auditorías Quincenales por Área con Actividad Semanal Continua (Lote 1 y 2) y Asignación de Montserrat
*   **1. Frecuencia Quincenal por Área con Auditorías Todas las Semanas:**
    *   **Clarificación y Enfoque de Distribución Continua:** Las auditorías de cada sector/área son quincenales (cada sector se audita exactamente cada 14 días), pero el equipo mantiene auditorías activas todas las semanas. Para lograr esto sin sobrecargar a los auditores ni dejar semanas en blanco, los sectores de las 3 binas se distribuyeron equitativamente en dos lotes quincenales alternos:
        *   **Lote 1 (Semana A):**
            *   Lunes: Sector 1 (Bina A), Sector 2 (Bina B), Sector 5 (Bina C) + Sector 6 (Mensual si aplica).
            *   Viernes: Tool Room (Bina A).
        *   **Lote 2 (Semana B):**
            *   Lunes: Sector 3 (Bina A), Sector 4 (Bina B), Sector 7 (Bina C) + Sector 8 (Mensual si aplica).
    *   **Resultado Operativo:** Cada semana hay entre 3 y 5 auditorías programadas, y cada área o sector individual tiene su ciclo quincenal riguroso (ej. Sector 1 en Sem 1 y Sem 3; Sector 3 en Sem 2 y Sem 4).
    *   **Actualización en Base de Datos (Supabase):**
        *   Los eventos de `calendar_events` se redistribuyeron por lotes:
            *   23 de Noviembre: Lote 1 (Sectores 1, 2, 5, 6) + 27 de Noviembre (Tool Room).
            *   30 de Noviembre: Lote 2 (Sectores 3, 4, 7, 8).
            *   7 de Diciembre: Lote 1 (Sectores 1, 2, 5) + 11 de Diciembre (Tool Room).
            *   14 de Diciembre: Lote 2 (Sectores 3, 4, 7).
    *   **Tablero de Previsualización (`renderAutoSchedPreviewBoard`):** Cada semana se etiqueta claramente como `Lote 1: Sectores 1, 2, 5 + Tool Room` o `Lote 2: Sectores 3, 4, 7`, mostrando a los 3 auditores activos con carga balanceada todas las semanas.
*   **2. Sustitución de Alisson por Montserrat en Asignaciones de Auditorías:**
    *   **Exclusión de Alisson y Asignación de Montserrat:** Alisson queda completamente excluida de las asignaciones de auditoría automáticas y manuales por defecto, quedando el equipo oficial de auditores integrado por **Montserrat**, **Jose** y **Gema**.
    *   **Base de Datos en Supabase (`calendar_events`):**
        *   Se actualizaron todos los registros históricos y futuros que tenían asignada a `Alisson` para reasignarlos formalmente a `Montserrat`.
        *   Se recalendarizaron los eventos hacia inicios de diciembre para reflejar la periodicidad quincenal en piso.
    *   **Interfaz de Calendario:**
        *   **Leyenda:** Se actualizó el chip con el nombre de `Montserrat` en color morado (`#800080` con borde `#5a005a`).
        *   **Modal de Edición / Programación Individual (`#calendar-event-modal`):**
            *   Selector de auditor predeterminado a `Montserrat`.
            *   Checkboxes canónicos por bina: `Sector 1 (Bina 1 - Montserrat)`, `Sector 3 (Bina 1 - Montserrat)` y `Tool Room (Sector 1 - Viernes - Montserrat)`.
        *   **Orden y Colores de Chips:** `AUDITOR_ORDER` y `auditorFallbackMap` mapean a `Montserrat` para los sectores de Bina A y áreas asociadas, renderizando chips en `#800080`.
    *   **Ciclos de Rotación Oficial y Sorteo:**
        *   `SECTOR_ROTATION_CYCLE`: Rotación 1 (Bina A: Montserrat, Bina B: Jose, Bina C: Gema), Rotación 2 (Bina A: Gema, Bina B: Montserrat, Bina C: Jose), Rotación 3 (Bina A: Jose, Bina B: Gema, Bina C: Montserrat).
        *   `SECTOR_MONTHLY_ROTATION`: Rotación de Sectores 6 y 8 entre Montserrat, Jose y Gema.
        *   `assignMode === 'random'`: Baraja de manera imparcial el pool `['Montserrat', 'Jose', 'Gema']`.
    *   **Parser de Acciones (`getActionAuditor`):** Detección ampliada en `knownAuditors` para reconocer tanto `Montserrat` como `Montse` desde los CSVs de auditorías y asociar debidamente las acciones.

### [Noviembre 2026] - Corrección de Schema Cache al Cargar CSV (`Could not find the 'auditor' column of 'actions'`)
*   **Causa Raíz:** En `processFile()` (carga de archivos CSV en la sección de Data), al extraer el auditor de las columnas F y P, se habían dejado las propiedades `auditorName: auditorVal` y `auditor: auditorVal` dentro del objeto JavaScript retornado. Al ejecutarse `runUpsert()`, la función `supabaseClient.from('actions').upsert(chunk)` intentaba enviar esas columnas directamente a Supabase. Dado que la tabla `actions` en Supabase no posee una columna `auditor` (conforme a la Regla Arquitectónica 1), PostgREST rechazaba la operación con el error *"Could not find the 'auditor' column of 'actions' in the schema cache"*.
*   **Solución Aplicada:**
    1.  **Limpieza en `processFile()`:** Se eliminaron las propiedades `auditor` y `auditorName` del objeto que se retorna para upsert. El auditor se almacena exclusivamente mediante esteganografía dentro de `comments` bajo la etiqueta `\nAUDITOR:${auditorVal}` (Regla 2), donde el frontend lo extrae de forma transparente al leer los datos.
    2.  **Sanitización Blindada en `runUpsert()`:** Se incorporó un mapeo de proyección estricta (`sanitizedChunk`) que filtra y envía única y exclusivamente las 11 columnas oficiales de la tabla `actions` (`actionId`, `auditId`, `location`, `cleanLocation`, `responseScore`, `department`, `owner`, `status`, `dueDate`, `openDate`, `comments`), blindando el sistema contra cualquier propiedad auxiliar o futura que intente colarse en la base de datos.
    3.  **Encabezados Anti-Caché en `<head>`:** Se agregaron las meta etiquetas `Cache-Control: no-cache, no-store, must-revalidate`, `Pragma: no-cache` y `Expires: 0` en `index.html` para evitar que los navegadores retengan copias obsoletas en caché de versiones anteriores que aún contenían la columna no soportada.

### [Diciembre 2026] - Rol Exclusivo `gembauser` (Acceso Solo a Gemba Walks)
*   **Nuevo Rol RBAC (`gembauser`):**
    *   Se agregó soporte completo en `applyRBAC()`, `startApplication()` y `switchTab()` para el rol `gembauser` (evaluado sin sensibilidad a mayúsculas/minúsculas).
    *   **Aislamiento Total de 5'S:** Para usuarios con rol `gembauser`, se oculta por completo el bloque de navegación `#nav-group-container-5s` ("Programa 5'S") y todas las vistas de 5'S (`#dashboard-content`, `#dashboard-empty-state`, `#main-header`, `#view-data`, `#view-calendar`, `#view-areas`, `#view-cross-audit`, `#view-weekly-audits`, `#history-view`, `#detail-view`).
    *   **Navegación y Arranque Directo en Gemba:** Al iniciar sesión o restaurar sesión, el usuario aterriza directamente en `gemba-dashboard` con el menú de `Gemba Walks` expandido automáticamente (`Dashboard (Gemba)`, `Actions (Gemba)`, `Hacer Nuevo Gemba`) y el subtítulo del sidebar actualizado a `Gemba Walks`. Cualquier intento de invocar `switchTab()` con una pestaña fuera de Gemba redirige a `gemba-dashboard`.
    *   **Mejoras de Flujo Gemba:**
        *   `loadFromSupabase()` ahora actualiza `initGembaDashboard()`, `populateGembaAreasSelect()` e `initActionsEditor()` cuando el modo activo es `gemba`, evitando que `updateDashboard()` o `#dashboard-empty-state` interfieran.
        *   `populateEditorFilters()` filtra los responsables y estatus por el modo activo (`5s` vs `gemba`).
        *   `openGembaAdmin()` asegura la carga de áreas disponibles vía `populateGembaAreasSelect()`.
        *   `checkSession()` y `handleLogin()` ahora asignan `window.currentUserEmail` para que los reportes y salas Gemba reflejen el correo del usuario autenticado.
        *   `saveActionEdit()` refresca `initGembaDashboard()` y muestra el indicador `¡Guardado!` en `#nav-gemba-actions` cuando se edita en modo `gemba`.

### [Diciembre 2026] - Limpieza de Acciones Gemba, Campos Libres (Área/Auditor) y Restricción de Owners en Gemba
*   **Limpieza en Base de Datos (Supabase):**
    *   Se eliminaron las 21 acciones históricas de Gemba en `actions` (`department IN ('Gemba', 'Gemba Walk')`) y los 34 registros previos en `gemba_live_actions`, dejando intactas las acciones de 5'S.
*   **Campos Libres Temporales en Sala Gemba (sin borrar lógica dinámica):**
    *   **Áreas Visitadas (`#gemba-admin-areas`):** Se cambió temporalmente a `<input type="text">` dejando comentado el `<select>` original y conservando `populateGembaAreasSelect()` inactiva mediante `GEMBA_USE_DYNAMIC_AREAS = false`.
    *   **Auditor Principal (`#gemba-admin-auditor`):** Se removió la vinculación temporal a `list="gemba-auditors-list"` y se desactivó el llenado de opciones de auditores en `buildGembaDatalists()` mediante `GEMBA_USE_DYNAMIC_AUDITORS = false`, manteniendo intacto el código original.
*   **Restricción de Directorio de Owners para `gembauser`:**
    *   El botón `#btn-gemba-manage-owners` en `#view-gemba-admin` ahora inicia oculto por defecto (`hidden` + `display: none;`) y solo es revelado por `applyRBAC()` para Administradores.
    *   Se blindó `openManageOwnersModal()` para rechazar aperturas de roles no administradores y se evitó poblar `gemba-owners-list` para el rol `gembauser`.
