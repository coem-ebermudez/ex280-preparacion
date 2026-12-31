# Notas de estudio

Guarda aquí notas breves y vinculadas a los objetivos oficiales del EX280. Separa conceptos, procedimientos y diferencias por versión. Para iniciar una nota, copia [`plantilla-tema.md`](plantilla-tema.md).

## Guías disponibles

- [Despliegues en OpenShift](despliegues-openshift.md): probes, recursos, variables y operaciones habituales.
- [ImageStream e ImageStreamTag](imagestreams.md): conceptos, resolución de nombres, comandos y diagramas.
- [Prácticas inspiradas en los vídeos EX280](../../labs/playlist-ex280/README.md): cinco ejercicios con teoría, diagramas, soluciones comentadas y criterios de verificación.

## Organización sugerida

Puedes crear un archivo por tema o agruparlos en subcarpetas:

- `fundamentos/`: consola, `oc`, proyectos y recursos.
- `aplicaciones/`: imágenes, despliegues, configuración, servicios y rutas.
- `identidad-seguridad/`: usuarios, grupos, roles, cuentas de servicio y SCC.
- `red/`: conectividad, rutas y TLS.
- `operaciones/`: diagnóstico, cuotas, operadores, tareas, planificación y escalado.

Usa nombres descriptivos y evita duplicar la documentación oficial. Registra la versión del producto cuando un comportamiento, comando o API pueda variar.

## Convenciones

- Incluye la fuente y la fecha de consulta en las notas de datos sujetos a cambios.
- Señala explícitamente lo que depende de la versión; no conviertas una observación de un clúster en regla universal.
- Utiliza valores ficticios o marcadores en ejemplos. No añadas credenciales ni datos de acceso.
- Vincula las notas prácticas con el laboratorio correspondiente bajo `labs/`.
