# Informe de revisión de Sorteos El Ganador Co.

**Fecha de corte:** 10 de diciembre de 2026 (hora de Bogotá)  
**Alcance:** código local indicado para VS Code, rama de revisión en GitHub, flujo de ventas y administración, dependencias y lectura de infraestructura de Railway.  
**Límite:** este informe no certifica cumplimiento legal ni reemplaza una prueba de penetración independiente.

## Resumen del estado

| Área | Estado observado |
|---|---|
| Correcciones de aplicación | La rama de seguridad contiene correcciones de autenticación y ventas, validación de entradas y archivos, mitigaciones XSS/CSP y pruebas de capacidad. El PR sigue abierto y en borrador. |
| Pruebas en GitHub | El commit 65a8b9e (actualización de dependencias e informe) tuvo CI exitoso en la ejecución #28: 7/7 suites, 54/54 pruebas y cero vulnerabilidades. |
| Dependencias | En la copia local se actualizaron Jest, Nodemon y resoluciones transitivas. La auditoría completa local terminó con cero vulnerabilidades; hay que confirmar el mismo resultado en CI al actualizar el PR. |
| Copia local y GitHub | No son una sola versión todavía. La rama local y la rama remota tienen historiales divergentes y la copia local tiene cambios sin registrar. La actualización local de dependencias y este informe deben quedar sincronizados con la rama remota. |
| Producción | Railway informa que la API y PostgreSQL están Offline. No se observan copias de seguridad configuradas ni copias disponibles. No se hizo reinicio, restauración, cambio de variables, migración ni despliegue. |
| Legal, Search Console y Analytics | No están listos para publicar: faltan datos de la entidad, permiso del sorteo, dominio propio y propiedad/ID de GA4. No se inventaron esos datos ni se publicaron textos legales con marcadores. |
| Capacidad de 5.000 ventas | La CI anterior probó consultas paginadas sobre 5.105 ventas almacenadas y generación de 1.000 cartones. Eso no mide 5.000 ventas concurrentes ni un pico de tráfico real. |

## 1. Legal, privacidad, términos y cookies

En el código local revisado no se encontraron páginas de política de privacidad, términos de compra ni política de cookies. Tampoco se encontró una etiqueta de Google Analytics o un banner de consentimiento. La consulta externa directa de los dominios no pudo completarse desde este entorno por un fallo TLS del cliente Windows; eso no demuestra que Netlify esté caído.

Para Colombia, la clasificación del producto debe revisarse antes de publicar políticas o continuar sorteos. La Ley 643 define rifas y asigna competencia según su ámbito; Coljuegos explica que la autorización cambia según si la operación es nacional o territorial. El Decreto 1486 de 2024 también afecta la operación nacional de rifas. La entidad competente debe confirmar cuál régimen aplica a cada sorteo y qué permiso y obligaciones corresponden. [Ley 643 de 2001](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=4168), [guía de Coljuegos para rifas](https://www.coljuegos.gov.co/publicaciones/300612/guia_de_tramites/index.php), [Decreto 1486 de 2024](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=256696).

La Ley 1581 exige informar al titular sobre el tratamiento y obtener autorización cuando corresponda. La SIC ha señalado que las cookies que recogen datos personales también deben tratarse bajo ese marco. Por eso la política debe identificar responsable, datos, finalidades, derechos, canales para consultas/reclamos, conservación, encargados y transferencias. El formulario de compra debe registrar consentimiento informado y verificable, sin casillas preseleccionadas. [Ley 1581 de 2012](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981), [criterio de la SIC sobre cookies](https://sedeelectronica.sic.gov.co/sites/default/files/estados/072022/RE14028-2021.pdf#page=11), [criterio de la SIC sobre consentimiento](https://sedeelectronica.sic.gov.co/publicaciones/boletin-juridico/boletin/el-silencio-las-casillas-premarcadas-por-defecto-y-la-inaccion-no-constituyen-el-consentimiento-con).

Los términos deben describir precio y método de pago, cuándo queda confirmada una compra, reglas y fecha del sorteo, elegibilidad y edad, premios, entrega, cancelación/devolución, reclamaciones y autorización aplicable. La política de cookies debe enumerar las cookies/tags efectivamente instalados y su finalidad; si se incorpora Analytics, debe coordinarse con el aviso de privacidad y la elección del usuario.

**Datos que siguen faltando para preparar textos finales:** razón social y NIT, domicilio, correo de privacidad, alcance territorial, entidad/permiso/resolución de cada sorteo, datos del dominio registrado y responsable legal del tratamiento. El usuario confirmó que aún no cuenta con ellos. No publicar documentos con datos inventados.

## 2. Rendimiento, resiliencia y más de 5.000 ventas

La prueba automatizada de capacidad cubre la lectura administrativa paginada con 5.105 ventas y hay pruebas de generación de cartones. Es evidencia de que esa ruta puede manejar un conjunto acumulado de ese tamaño en el entorno CI. No hay prueba de carga concurrente, medición de p95/p99, límite de conexiones bajo múltiples réplicas, ni prueba de recuperación después de caída.

El backend mantiene un pool PostgreSQL configurable y el límite general de solicitudes actual es de 100 por IP cada 15 minutos en memoria de cada proceso. Esto no comparte contadores entre réplicas. La configuración de una instancia y un pool pequeño puede servir para tráfico bajo, pero no permite prometer concurrencia sin medirla. Antes de agregar réplicas, calcular réplicas por conexiones máximas del pool y dejar conexiones para migraciones y tareas de operación.

Mejoras recomendadas para staging:

1. Cargar un conjunto sintético de más de 5.000 ventas y cartones, verificar filtros, paginación e índices con datos realistas.
2. Ejecutar ventas simultáneas con números repetidos, reintentos de red y aprobaciones concurrentes; comprobar que no se asignen cartones duplicados ni se cobren totales distintos.
3. Aumentar gradualmente usuarios y frecuencia de compra mientras se miden latencia p50/p95/p99, errores, conexiones y bloqueos de PostgreSQL. Fijar objetivos después de acordar el tráfico esperado.
4. Probar cargas de comprobantes dentro del límite, colas de WhatsApp/OCR y reintentos sin duplicar mensajes o ventas.
5. Confirmar índices de estado/fecha y consultas del panel, caché estática del frontend y compresión. No hay medición de Core Web Vitals ni presupuesto de tamaño de descarga en los artefactos revisados.
6. Verificar respaldos automáticos y una restauración de prueba. No usar datos personales reales en staging.

La interfaz tiene ajustes para pantallas pequeñas y reduce animaciones en móviles y cuando se solicita movimiento reducido. Aún faltan mediciones separadas en móvil, tableta y escritorio con conexión lenta.

## 3. Google Search Console y dominio

La carpeta pública incluye robots.txt, que excluye /admin/. La ruta de administración también tiene una directiva noindex. Estas son señales para buscadores; nunca protegen una ruta ni sustituyen autenticación. Se encontró descripción pública y ajustes de seguridad en los artefactos revisados, pero no se encontró sitemap.xml ni etiquetas canonical. No se confirmó una propiedad de Search Console.

Recomendación: registrar y usar un dominio propio corto de marca, conservando la dirección Netlify actual como redirección durante la transición. Para público principalmente colombiano, probar primero la disponibilidad y derechos del nombre en .co; si no está disponible, considerar .com.co. La disponibilidad y titularidad no se comprobaron, así que esta recomendación no autoriza una compra. Mantener una URL canonical única.

Crear una propiedad de dominio en Search Console y verificarla con el registro DNS que entrega Google; publicar sitemap.xml y canonical, inspeccionar las páginas públicas y excluir administración/datos privados. Google explica que una propiedad de dominio requiere verificación DNS y que un sitemap ayuda al descubrimiento, pero no garantiza indexación. [Verificación de propiedad](https://support.google.com/webmasters/answer/9008080?hl=es), [crear y enviar sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).

## 4. Google Analytics

No se encontró Measurement ID ni etiqueta gtag/GTM en frontend/public. No hay Analytics configurado. Cuando el propietario cree la propiedad GA4, incorporar el ID que comienza por G-, definir consentimiento y aviso antes de cargar tags de medición, y medir vistas públicas y compras confirmadas. No enviar teléfono, nombre, comprobante, código de consulta, número de cartón ni datos de administración a Google Analytics. Excluir /admin/ de medición.

Google recomienda configurar el banner y el modo de consentimiento de acuerdo con el público y los tags utilizados; la política de privacidad debe reflejar la integración instalada. [Configuración de consentimiento de Analytics](https://support.google.com/analytics/answer/14546213?hl=es).

## 5. Hallazgos de producción y continuidad

La lectura de Railway del entorno production mostró:

- Los servicios bingo-app y Postgres están configurados en una región y con una réplica cada uno; el volumen de PostgreSQL es de 500 MB.
- El estado de salud actual de ambos servicios figura Offline. La vista de configuración del API apunta a un último despliegue fallido del 15 de junio de 2026; el historial también muestra despliegues posteriores en estado Removed y las transmisiones de logs consultadas no contienen eventos utilizables. La causa raíz no quedó confirmada.
- No hay cambios staged pendientes. El servicio de base de datos tiene un proxy TCP público. Hay un dominio Railway para la API y no hay dominio personalizado configurado en Railway.
- La herramienta de Railway informó cero copias de seguridad y cero calendarios de respaldo para el volumen. El análisis de PostgreSQL no pudo ejecutarse porque la base no está funcionando.
- OAuth solo deja ver los nombres de variables; oculta sus valores. No se pudo comprobar directamente NODE_ENV, calidad/longitud de JWT_SECRET, host de DATABASE_URL, allowlist real de CORS ni credenciales. No se copiaron ni divulgaron secretos.

Esto es un riesgo de disponibilidad y de recuperación prioritario. Antes de reiniciar, migrar o publicar código, el propietario debe revisar en Railway el motivo de apagado, estado íntegro del volumen y posibilidad de recuperación. Cuando la base vuelva a estar accesible, activar respaldos automáticos y probar restauración. Mantener PostgreSQL en red privada y retirar el proxy TCP público solo tras confirmar que no lo usa ninguna integración externa. No se realizó ninguna de esas acciones.

## 6. Cambios de código incluidos en la revisión

En la rama de seguridad se revisaron cambios ubicados principalmente en:

- backend/src/app.js y backend/src/middleware/auth.js: cabeceras, CORS, rate limit, validación de configuración y protección JWT de administración.
- backend/src/routes/admin.js y backend/src/routes/ventas.js: validación del servidor, autenticación, cálculo de importes y manejo de ventas/cartones existentes.
- backend/src/middleware/upload.js y backend/src/services/fileValidation.js: límite de 5 MB, allowlist y verificación del archivo.
- backend/src/migrations/008_security_integrity.sql y servicios de asignación/notificación: integridad y procesamiento de ventas.
- frontend/public/_headers, frontend/public/robots.txt, frontend/public/js/admin.js, frontend/public/js/compra.js y frontend/public/js/consulta.js: CSP/cabeceras, noindex, scripts externos, escape de datos y validación de enlaces PDF.

La actualización local de desarrollo quedó en backend/package.json y backend/package-lock.json: Jest 30.4.2 fijado a una versión que no aparece afectada por la alerta actual, Nodemon 3.1.14 y overrides de glob/minimatch. Tesseract.js sigue en backend porque el OCR lo utiliza; uuid y la dependencia OCR no utilizada de la raíz se retiraron en los cambios previos.

## 7. Lista completa de controles solicitados

El estado describe el código de la rama de seguridad y las verificaciones disponibles; no implica despliegue en producción.

| # | Control | Estado y brecha restante |
|---:|---|---|
| 1 | Autenticación | Parcial: bcrypt/JWT y rutas admin protegidas; faltan MFA, política de sesión/revocación y verificación de valores reales de producción. |
| 2 | Claves fuera del navegador | Parcial: credenciales de servicios están del lado servidor y el escaneo local de 73 commits no halló patrones de secretos de alta confianza. Confirmar que no se publique un preset de carga sin restricciones y habilitar escaneo continuo en GitHub. |
| 3 | Base de datos protegida | Parcial: uso de PostgreSQL parametrizado y diseño de red privada; hay proxy TCP público y no se pudieron revisar valores de conexión. PostgreSQL está Offline. |
| 4 | HTTPS | Parcial: se configuraron HSTS y cabeceras del frontend; Railway proporciona dominio HTTPS. La comprobación externa de estas URLs no terminó por TLS del cliente y debe repetirse desde un navegador/monitor externo. |
| 5 | Hash de contraseñas | Implementado en el código revisado con bcryptjs y coste 12; comprobar que todos los registros heredados fueron migrados a hash y no hay cuentas por defecto. |
| 6 | Validación en servidor | Parcial: validaciones de ventas, precios, permisos y archivos; revisar cobertura de cada campo y ruta, límites de longitud y errores de negocio. |
| 7 | XSS | Mejorado: escape de datos en panel/consulta, enlaces Cloudinary validados y CSP. Hacer prueba dinámica sobre todos los campos y respuestas. |
| 8 | Vigilancia de actividad sospechosa | Pendiente parcial: hay límites y logs de errores, pero falta auditoría inmutable de login/aprobación/rechazo, alertas y retención/alertado centralizados. |
| 9 | Rutas admin | Implementado parcialmente: middleware JWT y control de rutas; revisar permisos por rol y aislamiento de objetos, no solo que exista token. |
| 10 | Consultas parametrizadas | Implementado en consultas revisadas; completar barrido estático de todo el backend y casos de inyección en staging. |
| 11 | Variables locales y de producción | Parcial: ejemplos usan placeholders; los valores Railway están ocultos por OAuth. El estado Offline impide validación funcional. Confirmar configuración desde el panel sin compartir secretos. |
| 12 | Límite de peticiones | Parcial: 100 por IP/15 min en memoria y límite de login; usar almacenamiento compartido/WAF para varias réplicas y calibrar para redes móviles compartidas. |
| 13 | CORS | Parcial: allowlist de FRONTEND_URL en producción; el código permite solicitudes sin Origin. CORS no es control de autorización. Probar con el dominio definitivo y confirmar la variable real. |
| 14 | Cabeceras de seguridad | Implementado en parte: Helmet y _headers con CSP, HSTS, no-sniff, anti-frame y referrer policy; style-src conserva unsafe-inline y debe reducirse si el diseño lo permite. |
| 15 | Cookies de sesión | Pendiente: el JWT del panel se guarda en sessionStorage; no hay cookie HttpOnly/Secure/SameSite. Diseñar esto junto con el dominio final. |
| 16 | CSRF | Pendiente para una arquitectura de cookie. Con Bearer token enviado por header el riesgo CSRF típico baja, pero un XSS puede robar el token de sessionStorage. Añadir token CSRF y SameSite al migrar. |
| 17 | Recuperación de contraseña | Pendiente: no se encontró flujo de recuperación; por tanto no existen enlaces de recuperación con vencimiento. Implementar token de un uso guardado como hash y expiración corta. |
| 18 | Tipo y tamaño de archivos | Parcial/implementado: tope 5 MB, tipos permitidos y validación de firma; probar evasiones MIME, PDF dañado y límites en todas las rutas de carga. |
| 19 | Precios y pagos | Parcial: el servidor calcula precio/cantidad; revisión del comprobante y OCR son ayudas, no confirmación del banco. La aprobación es manual, sin webhook bancario verificado. |
| 20 | Debug de producción | Parcial: el backend valida varias variables al iniciar en NODE_ENV=production; no pudimos leer el valor real ni comprobar el estado del despliegue. |
| 21 | Dependencias vulnerables | Corregido en copia local: auditoría completa después de actualizar paquetes y overrides encontró 0 vulnerabilidades. Debe repetirse en CI tras subir el lockfile; el análisis previo había omitido devDependencies y encontró 23. |
| 22 | Paquetes no usados | Parcial: se quitaron uuid y OCR de la raíz; se conserva Tesseract.js en backend porque se usa. Revisar periódicamente imports y paquetes transitivos. |
| 23 | Archivos expuestos | Parcial: node_modules versionado fue retirado en el PR y se usan .env.example; /admin está excluido de búsqueda, lo cual no lo protege. No se verificó el contenido servido del dominio de producción por el fallo TLS. |
| 24 | Secretos en historial Git | Escaneo local de patrones de alta confianza sobre 73 commits: sin coincidencias. Esto no equivale a un escaneo exhaustivo ni confirma que GitHub secret scanning esté activo. |
| 25 | Rotar claves posiblemente filtradas | Sin evidencia confirmada de clave expuesta; los valores productivos no se pudieron inspeccionar. No se rotaron secretos. Si alguno fue compartido, revocar y rotar JWT, PostgreSQL, Cloudinary y Meta/Twilio de forma coordinada. |
| 26 | Revisión profunda | Revisión estática de rutas, UI, dependencias y Railway completada; no se hizo pentest externo, fuzzing exhaustivo ni revisión legal profesional. |
| 27 | Prueba de protecciones | La CI del commit anterior pasó 7 suites/54 pruebas. Auditoría completa local: 0 vulnerabilidades. Dos suites locales sin BD pasaron 9/9 pruebas; la suite completa no pudo conectar PostgreSQL y falló 45 casos por esa dependencia, no por aserciones funcionales. |
| 28 | Informe completo | Entregado en este documento; actualizar tras sincronizar rama, resolver la caída y repetir CI/producción. |

## 8. Diferencia entre la copia local y el PR

El PR #1 está abierto, en borrador y mergeable; no está fusionado. La rama remota quedó en 65a8b9e después de subir informe y dependencias. La copia local en VS Code tiene el mismo nombre de rama, pero su HEAD era ad5a2d4; Git reportó 20 commits que solo están en la rama remota y 5 que solo están en la local, además de cambios locales sin registrar. Un fetch no pudo escribir .git/FETCH_HEAD: el archivo tiene una regla de Windows que deniega escritura a esta sesión, incluso después de conceder acceso a .git.

Por eso aún no es correcto decir que el repositorio local y GitHub contienen un único historial sincronizado. Antes de unirlos hay que preservar los cambios de ambos lados, revisar conflictos de rutas de ventas/admin y volver a ejecutar CI. La actualización de dependencias subida al PR pasó CI #28; esa ejecución valida la rama remota, no los cambios locales divergentes que siguen sin registrar.

## 9. Orden de trabajo recomendado

1. **Disponibilidad y datos:** revisar Railway, causa de Offline, logs que conserve el proveedor e integridad del volumen. No reiniciar ni restaurar a ciegas; confirmar primero si hay datos y cómo recuperarlos.
2. **Respaldo y red de base de datos:** restablecida PostgreSQL, configurar copias automáticas, probar recuperación y retirar el proxy TCP público tras inventariar consumidores externos.
3. **Unificar Git:** conciliar los historiales local/remoto y cambios sin registrar sin descartar archivos; subir el conjunto resultante; exigir CI nuevo verde.
4. **Staging:** desplegar allí, verificar compra, aprobación, consulta, WhatsApp, administración, dispositivos y carga progresiva con más de 5.000 ventas acumuladas y usuarios concurrentes definidos.
5. **Legal:** confirmar clasificación/permiso y aportar los datos de la entidad antes de redactar/publicar políticas y términos.
6. **Dominio y Google:** registrar el dominio elegido, configurar DNS/TLS, canonical, sitemap y Search Console.
7. **Analytics y sesión:** acordar ID GA4 y consentimiento; decidir dominio/API, después implementar cookie HttpOnly y defensa CSRF.
8. **Producción:** solo después de recuperación, staging y CI; pedir autorización específica para fusionar/desplegar y para cada cambio de infraestructura que pueda afectar ventas o datos.

## 10. Decisiones y materiales que debe aportar el propietario

- Datos de la entidad y del responsable de privacidad; permiso/resolución y autoridad competente para los sorteos.
- Dominio registrado elegido y acceso DNS para añadir los registros de Netlify y Search Console. No compartir credenciales del registrador.
- Cuenta/propiedad de Google Analytics 4 y Measurement ID, si desea Analytics.
- Para validar Railway: revisar en el panel los valores efectivos de NODE_ENV, URL privada de PostgreSQL, secreto JWT y FRONTEND_URL; compartir solo confirmaciones sí/no, nunca sus valores.
- Confirmar si alguna oficina, proveedor o integración externa usa el proxy TCP público de PostgreSQL antes de retirarlo.
- Autorizar por separado la sincronización final/merge del PR, cualquier restauración o cambio de Railway y el despliegue en producción.

