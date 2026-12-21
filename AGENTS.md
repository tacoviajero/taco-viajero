# Taco Viajero: guía de trabajo para Codex

## Proyecto y fuentes

Sitio estático bilingüe de Taco Viajero: HTML, CSS y JavaScript nativo. Node.js se usa para el servidor de desarrollo. Existe repositorio Git con remoto `https://github.com/tacoviajero/taco-viajero.git`. No hay `package.json` ni comandos npm de compilación o pruebas definidos.

- [PROJECT.md](PROJECT.md): mapa operativo del código, rutas, publicación y contexto.
- `docs/validation.md`: comprobaciones proporcionales y límites de la evidencia.
- [docs/DECISIONS.md](docs/DECISIONS.md): registro canónico de decisiones.
- [docs/BACKLOG.md](docs/BACKLOG.md): seguimiento operativo único de pendientes.
- [Engineering Standards 1.3.3](https://github.com/tacoviajero/engineering-standards/commit/69af354257cb64e60aa82482d3b9b6cc9a331eb2): referencia global de la propuesta de adopción.
- Políticas globales [de gobernanza](https://github.com/tacoviajero/engineering-standards/blob/69af354257cb64e60aa82482d3b9b6cc9a331eb2/policies/project-governance.md), [de esfuerzo y validación](https://github.com/tacoviajero/engineering-standards/blob/69af354257cb64e60aa82482d3b9b6cc9a331eb2/policies/effort-validation.md) y [de interfaces responsive](https://github.com/tacoviajero/engineering-standards/blob/69af354257cb64e60aa82482d3b9b6cc9a331eb2/policies/ui-responsive.md).
- `PRODUCT.md`: propósito, público, restricciones de contenido y marca.
- `DESIGN.md`: sistema visual y tokens; contrastar con el CSS vigente antes de modificar estilos.
- `manifest.md`: arquitectura, servicios y decisiones de contenido.
- `PORTAFOLIO_PROYECTOS_DIGITALES.md`: información de proyectos reales.
- `session-notes.md` y `AUDIT.md`: antecedentes históricos. Algunas decisiones difieren entre documentos; comprobar el código vigente y la instrucción actual del usuario antes de restaurar comportamientos antiguos. Una auditoría histórica describe su cobertura y fecha, no acredita el estado actual.

Al iniciar una tarea o recibir un handoff, consultar las fuentes vigentes aplicables e identificar su referencia. Reutilizar evidencia verificable y evitar lecturas redundantes. Mantener esta guía breve y enlazar la documentación existente.

## Coordinación y autorizaciones

| Rol | Plataforma | Proyecto | Chat |
| --- | --- | --- | --- |
| GESTIÓN | ChatGPT | Website Tacoviajero | Gestión sitio web Tacoviajero |
| EJECUCIÓN | Codex | Tacoviajero | EJECUCIÓN |
| VERSIONADO | Codex | Tacoviajero | VERSIONADO |
| DESPLIEGUE | Codex | Tacoviajero | DESPLIEGUE |

- GESTIÓN analiza, diseña soluciones y modificaciones documentales, define criterios de aceptación, revisa evidencia y prepara handoffs. Accede a GitHub exclusivamente en lectura mediante su conector directo. No crea ramas, commits ni PR, ni modifica o integra archivos.
- EJECUCIÓN implementa localmente cambios funcionales aprobados y realiza las validaciones pertinentes. No rediseña ni amplía unilateralmente el alcance.
- VERSIONADO materializa propuestas documentales aprobadas y realiza operaciones Git autorizadas. No reconstruye propuestas ni modifica funcionalidades.
- DESPLIEGUE realiza exclusivamente entregas autorizadas, verifica el entorno de destino y comunica el resultado.
- El propietario define prioridades, alcance y autorizaciones, y realiza o delega la aceptación correspondiente.

La propuesta, implementación, publicación de rama, integración, incremento comercial, etiquetado y despliegue requieren autorizaciones independientes. Preservar cambios ajenos y limitar cada intervención a su alcance autorizado.

Cada chat operativo entrega un único informe en el chat de origen. El propietario lo traslada manualmente a GESTIÓN. No localizar otros chats ni enviarles informes.

## Herramientas

GESTIÓN usa Instant cuando esté disponible y conectores directos autorizados. Tiene prohibido usar Codex Cloud, ChatGPT Work, agentes remotos y entornos de ejecución para consultar o modificar repositorios.

En Codex, priorizar terminal, código, APIs y herramientas programáticas. Usar Playwright headless por defecto para comprobaciones automatizadas de navegador. Reservar sesiones gráficas aisladas para necesidades justificadas. El control del escritorio, ratón, teclado y ventanas externas requiere autorización expresa y específica.

## Estructura y ejecución

- `index.html`: entrada con redirección al sitio español.
- `es/` y `en/`: páginas por idioma, con rutas que pueden tener nombres diferentes.
- `css/styles.css` y `js/main.js`: estilos y comportamiento compartidos.
- `assets/`: imágenes y recursos; `tours/`: recorridos independientes.
- `.htaccess`: redirecciones de producción en Apache.

Ejecutar desde la raíz del proyecto en PowerShell:

```powershell
node dev-server.mjs
```

URL local: `http://127.0.0.1:5500/es/`; inglés: `http://127.0.0.1:5500/en/`. Para otro puerto:

```powershell
$env:PORT = '5501'
node dev-server.mjs
```

Reutilizar un servidor existente si corresponde a esta carpeta. El servidor local enlaza a `127.0.0.1`. El sitio se publica como archivos estáticos, sin compilación.

## Implementación

Conservar HTML semántico, CSS nativo y JavaScript vanilla. Proponer nuevas dependencias o una migración de tecnología cuando la tarea lo requiera y explicar su impacto antes de incorporarlas.

Usar PowerShell y UTF-8 conforme a las instrucciones globales. Mantener los cambios dentro del alcance solicitado y preservar decisiones aprobadas en las demás páginas y tamaños de pantalla.

En cambios compartidos, revisar el equivalente español e inglés, sus enlaces, canonical y hreflang cuando corresponda. Preservar el contenido editorial proporcionado por el usuario; confirmar el alcance de cualquier reescritura o traducción. Usar datos verificables para proyectos, precios y contacto.

Preservar los selectores y atributos `data-*` que enlazan HTML y JavaScript, los IDs usados por navegación, las rutas públicas y la correspondencia de idiomas. Revisar consumidores antes de cambiar CSS o JS compartido. El comportamiento móvil/tablet corresponde a `max-width: 900px`, escritorio a `min-width: 901px`; `620px` es un ajuste adicional para pantallas pequeñas.

Conservar el icono transparente, las fotografías y los tokens vigentes. Antes de renombrar, eliminar o sustituir un recurso, localizar todas sus referencias en HTML, CSS y atributos de galería (`data-src`). Respetar mayúsculas y extensiones para hosting sensible a su capitalización. Mantener rutas relativas correctas desde cada nivel y revisar los parámetros de versión de CSS/JS al publicar cambios compartidos. Los estilos y scripts están principalmente externalizados; la entrada, las redirecciones antiguas y el placeholder del tour contienen código inline existente.

## Seguridad y límites

Mantener secretos, credenciales, datos privados y archivos internos fuera de los recursos públicos. Evitar insertar texto del usuario con `innerHTML`; el formulario actual valida en cliente y abre el gestor de correo mediante `mailto:`, sin backend ni confirmación de entrega. Una integración de envío o almacenamiento requiere alcance explícito y revisión de privacidad y seguridad.

El servidor de desarrollo sirve archivos desde la carpeta de ejecución y sólo debe utilizarse localmente. Para publicar, seleccionar los archivos públicos indicados abajo. No convertir toda la raíz del proyecto en contenido público.

Informar problemas descubiertos fuera del alcance sin corregirlos. Preservar cambios ajenos. Commit, push, integración y despliegue requieren sus autorizaciones correspondientes. La política de `.gitignore` excluye documentación de raíz y `docs/`. Incorporar selectivamente los documentos autorizados al seguimiento de Git, conservando esa política.

Mantener coherentes las redirecciones de `hospitality-management` a `hometours360` en `dev-server.mjs` y `.htaccess` cuando se modifiquen esas rutas. Comprobar el comportamiento de Apache en el hosting para acreditar su funcionamiento en producción.

## Skills e integraciones

- Usar `$task-observer` en trabajo sustantivo y leer primero su memoria global según las instrucciones globales.
- Usar `impeccable` para tareas de interfaz y diseño; leer su `SKILL.md` y las referencias aplicables.
- Usar 21st cuando ayude a buscar referencias o componentes. Buscar devuelve metadatos; obtener código consume el cupo del servicio según el plan. Considerar ese consumo al elegir qué componentes recuperar.
- Los componentes React/shadcn de 21st requieren evaluar compatibilidad con este sitio vanilla. Adaptar el componente al proyecto y al sistema visual; una referencia visual puede bastar sin importar su código.

## Verificación proporcional

Aplicar las políticas globales referenciadas y la estrategia específica de [docs/validation.md](docs/validation.md).

- Antes de actuar, identificar brevemente componente, nivel de riesgo (1 bajo, 2 moderado, 3 alto), comprobaciones necesarias y condición de cierre. El riesgo depende del impacto, no del tamaño del diff.
- Empezar por la comprobación más específica; ampliar sólo por evidencia o dependencia técnica concreta. Administrar tiempo, tokens y recursos; respetar comprobaciones obligatorias del repositorio o CI que existan, proponiendo por separado cualquier cambio de esa obligación.
- Reutilizar evidencia disponible y verificable sólo si código, dependencias y condiciones relevantes siguen siendo equivalentes y no hay obligación de repetirla. Una afirmación de otro chat sin evidencia no basta.
- Ante un fallo, diagnosticar su relación con el cambio y repetir sólo las comprobaciones invalidadas por una corrección autorizada. Después de dos intentos fallidos de corregir el mismo problema, detenerse y presentar el diagnóstico antes de continuar.
- Completar operaciones rutinarias autorizadas; solicitar decisión cuando se necesite ampliar sustancialmente el alcance, incorporar dependencias importantes o cambiar arquitectura. Registrar y reportar problemas ajenos a la tarea.
- Terminar al cumplir aceptación y comprobaciones necesarias, sin fallos relacionados que impidan cerrar y con limitaciones documentadas. Detenerse también ante decisiones funcionales no autorizadas, límite de reintentos o una verificación necesaria bloqueada que requiera decisión del propietario.

Al cerrar, comunicar cambios, comprobaciones y resultados, aspectos sin verificar y su motivo, y bloqueos en el informe único. Distinguir revisión estática, sintaxis, navegador y hosting. Los resultados históricos de `AUDIT.md` no sustituyen evidencia actual verificable.

## Publicación

Archivos públicos: `.htaccess`, `index.html`, `css/`, `js/`, `assets/`, `es/`, `en/` y `tours/`.

Mantener las instrucciones de agentes, documentación interna, `info/` y `dev-server.mjs` fuera del paquete público. Publicar requiere una solicitud que autorice el despliegue.
