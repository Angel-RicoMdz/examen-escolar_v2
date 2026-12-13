V5.7 — Banco por unidad de aprendizaje
1. Respalde la base de datos. Si tiene V5.6, ejecute únicamente supabase_actualizar_v5_7.sql. Para una instalación nueva, ejecute primero el SQL completo V5.2 y después las migraciones V5.3 y V5.7.
2. La migración asigna Arquitectura de robots a todos los registros del banco que no tengan materia (incluidos los de otros profesores, si existen). No altera preguntas de exámenes ni elimina registros. Si hay otros profesores con bancos de otras materias, revise antes de ejecutar.
3. Sustituya index.html, script.js y style.css en GitHub Pages; recargue con Ctrl+F5. Conserve logo-fime.png.
4. Seleccione plan y unidad de aprendizaje en el editor. Solo aparecen preguntas de esa materia. Las preguntas incorporadas siguen en verde. Guardar en banco usa la materia actual. Las materias homónimas de planes 401 y 440 comparten banco, sin distinción de mayúsculas y acentos. Los laboratorios son materias independientes. Se permite la misma pregunta en bancos de materias distintas, pero no duplicarla dentro del mismo banco.
5. Pruebe: Arquitectura de robots muestra las preguntas anteriores; cambie a Sensores y actuadores (si no hay preguntas nuevas debe estar vacío); guarde una pregunta, vuelva a Arquitectura y confirme que no aparece allí. Copie un examen y compruebe el color de preguntas incorporadas.
6. La antigua función de guardado del banco queda deshabilitada para evitar registros sin materia. Actualice todos los navegadores. No se ejecutó SQL remoto.


V5.6 — Imágenes locales y separación visual de preguntas
Actualizar index.html, script.js y style.css. No ejecutar SQL adicional si ya tiene V5.5.
En cada pregunta, seleccione PNG/JPG/WebP desde su dispositivo. La imagen se reduce a un máximo inicial de 1600 px y aproximadamente 360 KB, y se guarda en el campo image_url como data URI al guardar el examen o banco. No requiere URL externa ni bucket nuevo. Se conservan enlaces HTTPS. Evite imágenes muy pequeñas de texto y revise la vista previa; la reducción puede afectar detalles. Muchas imágenes aumentan el tamaño de la base de datos y el tráfico. El archivo original no se conserva.
Pruebe crear una pregunta con imagen local, guardar, recargar, copiar el examen y abrir vista previa y cuenta de alumno. No se ha probado contra Supabase remoto.
El nuevo diseño verde distingue preguntas tanto en la vista previa como en el examen nativo. Microsoft Forms conserva su propio diseño.

VERSIÓN 5.4 — COPIAR EXAMEN

Si ya instaló V5.3, no ejecute SQL adicional. Sustituya index.html y script.js en GitHub Pages y recargue con Ctrl+F5.
En Crear o editar examen, seleccione un examen existente y pulse Copiar examen. Confirme que desea reemplazar el borrador del editor. Revise el título (se agrega (copia)), grupo, oportunidad y horario (por defecto, ahora hasta mañana). Pulse Guardar examen para generar un nuevo identificador. Se copian preguntas, claves, puntuaciones, configuración de archivos, imágenes por URL, encabezado y duración. No se copian autorizaciones, intentos, respuestas, notas, evidencias ni incidentes. Puede copiar un examen ya aplicado. Se utiliza la validación existente de preguntas duplicadas. Si es Microsoft Forms, el enlace sigue siendo el mismo: cree un formulario independiente en Microsoft Forms y cambie el enlace si necesita separar respuestas externas.
Prueba recomendada: copie un examen con entregas, cambie grupo, guarde y verifique que el original conserva sus resultados y la copia no tiene alumnos autorizados.

FIME | Evaluación Híbrida V5.3
ACTUALIZACIÓN DESDE V5.2
1. Respalde su base de datos y evidencias antes de actualizar.
2. Ejecute supabase_actualizar_v5_3.sql en SQL Editor de su proyecto, como postgres.
3. Suba index.html, script.js, style.css y logo-fime.png a GitHub Pages y recargue con Ctrl+F5.
Si viene de V5/V5.1, ejecute antes supabase_actualizar_v5_2.sql. Si viene de V4 o anterior con el esquema original, ejecute primero supabase_hibrida_v5_2_completo.sql.

VISTA PREVIA
En Crear o editar examen: Ver como alumno (guardado) usa el examen seleccionado; Ver como alumno (borrador) usa el editor actual. En Supervisión: Ver como alumno usa el examen seleccionado. Las preguntas nativas comparten el renderizador del alumno: encabezado, controles, puntos, imágenes y KaTeX. No crean intentos ni escriben respuestas, archivos o incidentes; la entrega es simulada y no hay temporizador real. Si hay aleatorización, se muestra una muestra del orden posible. La vista de Forms carga el formulario real: no envíe respuestas de prueba, ya que Forms puede registrarlas.

BORRAR ENTREGA
En Supervisión y resultados, elija un examen nativo, identifique al alumno entregado y pulse Borrar entrega. Confirme y escriba BORRAR. Se eliminan de forma irreversible el intento, respuestas, puntuaciones, retroalimentación y registros de evidencias. La aplicación intenta borrar los objetos físicos por la API Storage; si falla, el botón Limpiar evidencias eliminadas permite reintentar (también permite limpiar objetos huérfanos de intentos borrados). Los incidentes se preservan en hy_reset_audit y aparecen en el historial junto con la fecha y el usuario docente responsable de la eliminación (teacher_id en la tabla de auditoría). No elimina usuarios, autorizaciones ni preguntas. El alumno puede iniciar un nuevo intento si el horario sigue abierto, con nuevo ID y nuevo plazo limitado por el cierre original. No permite borrar intentos activos ni exámenes de Forms; las respuestas de estos se gestionan en Microsoft Forms. Los exámenes con intentos históricos siguen protegidos frente a cambios. Si una carga estaba en tránsito, vuelva a ejecutar la limpieza después. La eliminación no borra respaldos o archivos previamente descargados.

PRUEBAS V5.3
- Compare vista previa guardada y borrador con alumno de prueba; verifique controles, ecuaciones y encabezado. Asegúrese de que la vista previa no cree intentos ni archivos.
- Con dos alumnos, entregue respuestas y evidencias; borre solo una entrega, verifique que la otra siga intacta, que el historial anterior se conserve y que el alumno pueda volver a iniciar en horario. Verifique ausencia de archivos pendientes. Pruebe rechazo para un alumno que llame a la función de borrado y un docente no propietario.
- Pruebe cierre de horario: borrar una entrega no amplía el plazo. Pruebe la actualización de la pantalla del alumno si estaba abierta la entrega antigua.
- Se verificó sintaxis JavaScript y referencias HTML de esta versión; SQL y navegador no se ejecutaron contra un proyecto real.

--- DOCUMENTACIÓN DE V5.2 Y ANTERIORES (histórica) ---
FIME | Evaluación Híbrida V5.2
ACTUALIZACIÓN DESDE V5 O V5.1
1. Respalde la base de datos. En SQL Editor ejecute solamente supabase_actualizar_v5_2.sql.
2. Suba index.html, script.js, style.css y logo-fime.png a la misma carpeta de GitHub Pages.
3. Recargue sin caché (Ctrl+F5). No elimine cuentas, tablas ni exámenes.
Si viene de V4 o anterior (con las tablas originales de perfiles y estados ya creadas), utilice supabase_hibrida_v5_2_completo.sql en lugar del archivo de actualización.

NOVEDADES
- Los botones muestran presión visual, estado de procesamiento y foco. Se bloquean clics simultáneos mientras se ejecuta el mismo botón asíncrono.
- El total se actualiza al agregar/quitar preguntas o editar sus puntos; se muestra en vista previa y examen nativo. El total de Forms es manual, no se consulta Microsoft.
- Se identifica un duplicado por el mismo enunciado (ignorando espacios repetidos) y la misma URL de imagen, independientemente de la clave, opciones o puntuación. Se conservan mayúsculas/minúsculas por las expresiones matemáticas. No se insertan duplicados desde el banco/importador y no se permite guardar exámenes nuevos/editados con duplicados. SQL aplica la validación. Duplicados históricos del banco se ocultan sin borrar filas; al borrar uno puede reaparecer otro histórico. Los exámenes anteriores no se alteran automáticamente. Si necesita variantes del mismo enunciado, distíngalas explícitamente en el texto.
- Encabezado institucional editable por examen: semestre, academia, tipo, revisión, vigencia, código, logo opcional. Materia, grupo y título provienen del examen. En un examen nuevo, si existe una configuración guardada de la misma materia, se reutilizan sus datos institucionales al cambiar la materia. Verifique academia y datos vigentes. Los valores iniciales de revisión/fecha/código/semestre se tomaron de la captura facilitada, no de una validación institucional. El escudo incluido es un recorte de esa captura; puede reemplazar logo-fime.png con un archivo oficial de mejor resolución.
- El encabezado es del portal, no modifica el documento de Microsoft Forms. Se mantiene el renderizado KaTeX en enunciados y opciones de respuesta.

PRUEBAS ANTES DE USAR
A. Crear un examen nativo con preguntas de 10 y 20 puntos; comprobar total 30. Cambiar puntos y quitar/agregar preguntas.
B. Guardar una pregunta dos veces en el banco, insertar dos veces e importar una duplicada. Debe conservarse una sola. Intentar guardar dos enunciados idénticos con la misma imagen: debe rechazarse.
C. Guardar un examen con academia/semestre/tipo distintos, volver a cargarlo para editar y verificar que se conservan. Abrir con alumno de prueba y revisar encabezado, opciones LaTeX, archivos y bloqueo.
D. Verificar en celular, incluido desplazamiento de matrices largas.
No se ha ejecutado la migración en su proyecto remoto.

--- MANUAL GENERAL DE LA V5 (funciones conservadas) ---
FIME | PLATAFORMA DE EVALUACIÓN HÍBRIDA V5
Dr. Mario Angel Rico-Mendez

INSTALACIÓN (no instalar nada en equipos de alumnos)
1. Respalde su proyecto Supabase y repositorio. Este SQL requiere las tablas profiles y exam_status del SQL original. No borra cuentas, ni historial V2/V3. No hace falta ejecutar otra vez la migración anterior.
2. En Supabase > SQL Editor, ejecute supabase_hibrida_v5_2_completo.sql completo. Revise que su cuenta tenga role='teacher': SELECT email, role FROM public.profiles;
3. En Authentication > Users cree o invite a los alumnos que aún no tienen cuenta; desactive registro público en configuración Auth. Use correos verificados, contraseñas individuales. No exponga claves secret/service_role. La clave publicable ya está configurada en script.js.
4. Suba index.html, script.js y style.css al mismo directorio de GitHub Pages (HTTPS). No suba el SQL si no lo desea. Recargue con Ctrl+F5. Se necesitan conexiones a Supabase y CDN de JS.
5. Inicie sesión como profesor y cree un examen. Ajuste fecha de apertura/cierre en hora local; servidor guarda UTC y limita duración por alumno. Nativo: agregue preguntas y claves; Forms: pegue enlace de respuesta (no edición), idealmente público para incrustar.
6. Asignar alumnos: seleccione examen, archivo Excel y hoja; indique primera fila real. B matrícula, C nombre, D correo, Z segunda oportunidad (editables). Si no indica última fila, termina en primer nombre vacío después del inicio de datos. Filtro NP excluye NC y APR 1a; filtro NP y notas <70 también excluye NC y APR 1a. Revise la vista previa y autorice. Puede pegar correos en su lugar. Autorizar agrega/actualiza lista, no crea cuentas ni revoca autorizaciones previas. El panel señala 'Sin cuenta'.
7. Alumno accede a la misma URL y ve solo sus exámenes asignados. Al iniciar se fija plazo; un intento por examen. Recarga reanuda respuestas nativas guardadas. La pantalla completa es opcional según soporte del navegador. Al entregar se cierra intento. En Forms, enviar allí primero y confirmar finalización del portal; esto no verifica que Microsoft haya recibido respuestas.
8. Profesor: Supervisión y resultados > seleccione examen > activar sonido (opcional). Incidentes nuevos vía Realtime y consulta cada 5 s. Bloqueo manual para intentos iniciados, desbloqueo conserva historial y plazo. Las consultas del alumno también cada 5 s; las restricciones de guardado/entrega nativa se aplican en servidor. Última señal no equivale a presencia confirmada. En Revisar puede puntuar respuestas abiertas. Exportar resultados descarga XLSX con incidentes recientes (hasta 1000).
9. Pruebe con dos navegadores y cuentas reales de prueba: alumno autorizado y no autorizado, cambios de pestaña, recarga, bloqueo/desbloqueo, guardado, entrega, plazo vencido, exportación, acceso móvil. No aplique a un grupo real hasta verificar.

LIMITACIONES / ALCANCE
- Forms público: un alumno puede recuperar enlace y eludir portal. Forms institucional puede abrir ventana aparte o rechazar iframe; el portal no puede bloquear ni supervisar esa ventana ni calificar sus respuestas. No se evita la pérdida de respuestas no enviadas al retirar iframe.
- Web: ocultación de página no distingue minimizar de cambiar pestaña; pantalla completa depende del navegador; eventos de portapapeles solo en página propia, sin leer su contenido. Eventos son señales, no prueba de copia; pueden perderse si se cierra navegador o hay desconexión. No hay vigilancia fuera de la página ni protección infalible contra manipulación del cliente, otros dispositivos o sesiones simultáneas.
- Tiempo: el servidor rechaza guardados después del plazo. La entrega de respuestas guardadas al vencer se ejecuta cuando el alumno sigue conectado o vuelve a abrir su intento; no hay tarea programada. Si bloqueado, requiere desbloqueo para entregar. La pérdida de red puede impedir guardar las últimas respuestas. El plazo sigue corriendo durante bloqueo.
- Preguntas nativas: opción única, múltiple (coincidencia exacta de conjunto), verdadero/falso, numérica (tolerancia absoluta), abierta (manual). Aleatoriza orden de preguntas, no de opciones. Incluye banco reutilizable, imágenes HTTPS, LaTeX, edición antes del primer intento e importación de preguntas. No incluye revocación individual de acceso. No migra automáticamente el contenido de Forms ni el historial antiguo a los nuevos intentos.
- Migración no ejecutada remotamente; se verificó sintaxis JS y referencias HTML. Realice pruebas de SQL y permisos con cuentas reales. El proyecto requiere el esquema original; si usa otro proyecto configure URL y clave publicable.

NOVEDADES V5
- Crear o editar: seleccione examen y Cargar para editar; solo se permite editar si nadie ha iniciado. Nuevo examen reinicia el editor. Las preguntas se guardan con Guardar examen.
- Banco: Guardar en banco desde cada pregunta, Actualizar banco, Insertar o Eliminar del banco. Copiar una pregunta no modifica su original.
- Importación: descargue plantilla Excel desde el editor. Tipos: single, multiple, boolean, number, open, file, mixed. Opciones y claves múltiples separadas por |. Para open/mixed/file deje clave vacía. Imagen: URL HTTPS de confianza. LaTeX: $...$ o $$...$$. Código: texto monoespaciado si se presenta en el enunciado como texto; no se ejecuta.
- Evidencias: el profesor configura extensiones, máximo 1–50 MiB por archivo y 1–10 archivos. Bucket privado hy-evidence con techo de 50 MiB; el límite global del proyecto puede ser menor. El alumno puede adjuntar y retirar antes de entregar. Cada carga confirmada queda registrada con fecha y nombre. Las preguntas de archivo y mixtas se califican manualmente. No hay obligación de adjuntar para entregar.
- Al abrir el selector de archivos se aplica una gracia local de hasta 15 segundos para ocultación/salida de pantalla completa; puede dejar eventos sin registrar. En móvil el comportamiento del selector varía. No es una medida antifraude infalible.
- Límites por pregunta se validan al registrar el objeto real; un cliente modificado podría subir objetos no registrados hasta el techo del bucket, que no cuentan como respuesta. Revise consumo y limpie archivos huérfanos mediante Storage API o Dashboard, nunca borrando metadata directamente. La extensión no certifica contenido ni ausencia de malware. No abra archivos desconocidos sin revisarlos. No hay análisis antivirus.
- Revisar: descargue adjuntos y puntúe preguntas abiertas/archivo/mixtas; guarde retroalimentación. Alumno puede ver resultado provisional y pendientes desde Mis exámenes.
- Descarga de evidencias: ZIP por examen, carpetas por matrícula/intento/pregunta. Límite de 200 MiB por descarga desde navegador; por encima descargue archivos individuales. No incluye archivos de Forms.
- No se añadieron carga de imágenes desde editor (solo URL HTTPS), resaltado automático de código ni importación directa de Forms.
PRUEBAS ADICIONALES ANTES DE USAR
1. Verifique Storage > hy-evidence: privado. Dos estudiantes distintos no deben poder descargar evidencias ajenas.
2. Cree pregunta file y mixed; suba PDF e imagen, pruebe extensión y tamaño incorrectos, recarga, retirar archivo y entrega.
3. Bloquee mientras se intenta subir: no debe registrarse una evidencia posterior al bloqueo; una carga ya en tránsito puede dejar objeto huérfano. Pruebe desbloqueo y entrega.
4. Revise/califique y descargue ZIP. Pruebe edición antes de iniciar y rechazo después de iniciar. Pruebe banco, Excel, LaTeX y móvil.
5. Compruebe que la migración V5 no altera usuarios ni intentos V4. SQL no ejecutado en servidor real; pruebas estáticas locales solamente.

V5.5 — Banco y planes 401/440
Actualice index.html, script.js y style.css. No requiere SQL nuevo si ya usa V5.4: el plan se guarda en header.plan (JSON existente). El banco se carga al iniciar sesión como profesor; verde significa incorporada al examen abierto, gris disponible. Al quitar o cambiar una pregunta se actualiza el estado. El botón Insertar se deshabilita si ya está incluida. La selección del plan filtra sugerencias de materias y academias; al elegir una materia reconocida asigna su academia automáticamente. Los campos admiten captura manual para excepciones. Los exámenes históricos sin plan conservan sus datos y aparecen sin plan hasta que se seleccione uno. Verifique los nombres del catálogo contra la documentación institucional. Pruebe con una copia de examen antes de aplicar cambios.
