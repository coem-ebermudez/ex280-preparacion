# Prácticas inspiradas en vídeos EX280

Cinco ejercicios **originales**, inspirados en la [lista de reproducción EX280](https://www.youtube.com/playlist?list=PLnFCwVWiQz4nE1Y4UPRzJdN9DReAoobMn). No son una transcripción ni una reproducción de los enunciados del autor, ni garantizan reflejar el examen real.

Cada práctica presenta teoría y un diagrama antes del enunciado, objetivos observables, pasos para intentar el ejercicio, solución comentada, verificación, diagnóstico y limpieza. Los diagramas también están guardados como archivos Mermaid `.mmd` en [`diagramas/`](diagramas/).

| Vídeo | Práctica | Evidencia consultada |
|---|---|---|
| [1. Proyecto, roles, cuota y base de datos](https://www.youtube.com/watch?v=250cIQ9hY64) | [Proyecto, RBAC y base de datos](01-proyecto-rbac-db.md) | La descripción indexada menciona roles de proyecto, cuota de dos pods y una base MySQL. |
| [2. HTPasswd, grupos y permisos](https://www.youtube.com/watch?v=ufEtrMhvvNc) | [Identidad y grupos](02-identidad-grupos.md) | La descripción indexada menciona HTPasswd, permisos de clúster y proyecto, y grupos. |
| [3. Cuotas, límites y ruta segura](https://www.youtube.com/watch?v=9l8_jd9FIs4) | [Cuotas y ruta TLS](03-cuotas-limites-ruta.md) | La descripción indexada menciona cuotas, límites de proyecto y una ruta segura. |
| [4. Troubleshooting de planificación y memoria](https://www.youtube.com/watch?v=JZw0JSwbAII) | [Planificación y memoria](04-planificacion-memoria.md) | El título y la descripción indexados mencionan nodeSelector, taints/tolerations y memoria. |
| [5. Cuentas de servicio y autoscaling](https://www.youtube.com/watch?v=Y0JHWqvkRcc) | [Cuenta de servicio y escalado](05-cuenta-servicio-escalado.md) | El título indexado menciona cuentas de servicio, escalado y autoscaling. |

**Límite de evidencia:** se consultaron los resultados indexados de los títulos y las descripciones de los vídeos. La consulta directa de los cinco reproductores solicitó iniciar sesión y no proporcionó pistas de subtítulos; no se pudo acceder a sus transcripciones ni verificar las acciones en pantalla. Por ello, **ningún nombre, valor, solución ni criterio de estas prácticas se atribuye al vídeo**: son supuestos y propuestas didácticas, salvo los temas indicados arriba. No se afirma que la lista tenga solo cinco vídeos ni que se haya comprobado su orden directamente. La consulta se realizó el 31 de diciembre de 2026.

## Antes de comenzar

- Utiliza exclusivamente un clúster y proyectos de laboratorio autorizados, con permisos acordes a cada práctica. Los ejercicios son independientes; elige nombres libres y no reutilices recursos ajenos.
- La práctica 2 modifica autenticación de todo el clúster; la 4 requiere inspeccionar nodos. No las ejecutes en un entorno compartido o productivo. No se modifican taints ni etiquetas de nodos en los pasos.
- Los manifiestos son ejemplos educativos: ajusta imágenes, permisos, capacidades y versiones a tu entorno. No guardes contraseñas, tokens, kubeconfig ni claves privadas en el repositorio, historial o salidas compartidas.
- Las guías se basan en OpenShift 4 y `Deployment` de Kubernetes; versión de EX280, comandos `oc`, APIs, políticas de proyecto y capacidades del clúster pueden diferir. Comprueba los [objetivos oficiales](https://www.redhat.com/en/services/training/red-hat-certified-openshift-administrator-exam), la documentación de tu versión y `oc <comando> --help`.
- Todos los cambios y eliminaciones propuestos requieren revisar previamente que los nombres corresponden a recursos de prueba. No compartas salidas que incluyan información sensible.

## Cómo practicar

1. Lee contexto y requisitos; registra el estado original de recursos preexistentes.
2. Intenta el enunciado con los pasos del ejercicio antes de consultar la solución. Los nombres, valores y restricciones son datos didácticos inventados.
3. Verifica cada criterio, revisa los fallos sin suponer su causa y documenta lo aprendido.
4. Limpia solo lo creado para el laboratorio y restaura cualquier ajuste preexistente. Si no puedes comprobar el estado original, detente.
