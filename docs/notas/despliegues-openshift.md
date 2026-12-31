# Despliegues en OpenShift: guía práctica

Estos ejemplos usan un `Deployment` de Kubernetes llamado `web` con un contenedor también llamado `web`, ya existente en el proyecto activo. Usa solo un proyecto de práctica autorizado. Sustituye nombres, rutas y valores por los de tu aplicación; no se supone que el clúster o la imagen ya existan. Los cambios de plantilla crean nuevas réplicas y pueden interrumpir la aplicación.

**Dependencia de versión:** comprueba los objetivos vigentes de EX280 y la documentación de tu versión de OpenShift. Esta guía se centra en `Deployment` (`apps/v1`), no en `DeploymentConfig` (`dc`), que tiene mecanismos de despliegue y triggers distintos. Verifica las opciones con `oc set probe --help`, `oc set resources --help` y `oc rollout --help` en el cliente que uses.

En todos los ejemplos, `oc` es el cliente de OpenShift; `deployment/web` identifica el tipo y el nombre del recurso, y `-c web` selecciona el contenedor `web` de su plantilla de pod. Los nombres en mayúsculas son marcadores que debes sustituir, no comandos literales. Sin `-n PROYECTO`, se utiliza el proyecto activo. Las consultas no modifican el clúster; los comandos `set`, `scale` y `rollout undo` sí. Los comandos con `--help` solo muestran la sintaxis y opciones disponibles del cliente instalado, sin cambiar recursos; úsalos para comprobar compatibilidad antes de ejecutar un ejemplo.

## Inspección inicial

```bash
oc project
oc get deployment web
oc describe deployment web
oc get pods -l app=web
oc rollout status deployment/web
```

El selector `app=web` es solo un ejemplo: comprueba las etiquetas reales con `oc get pods --show-labels`. Para seleccionar el proyecto usa `oc project NOMBRE_DEL_PROYECTO`; confirma primero que es el entorno correcto.

| Comando | Recurso, uso y resultado esperado |
|---|---|
| `oc project` | Consulta el proyecto seleccionado en el contexto del cliente. Compruébalo antes de cambiar nada; muestra su nombre o informa de que no hay proyecto seleccionado. |
| `oc project NOMBRE_DEL_PROYECTO` | Cambia el proyecto activo del contexto local; requiere acceso al proyecto indicado. Úsalo antes de trabajar allí y confirma la selección con `oc project`. |
| `oc get deployment web` | Consulta el Deployment `web` y muestra una tabla con réplicas listas, actualizadas y disponibles. Úsalo para una vista rápida, no para diagnosticar por sí sola. |
| `oc describe deployment web` | Consulta el Deployment y presenta plantilla, condiciones y eventos asociados. Úsalo para revisar configuración y buscar causas de un rollout fallido. |
| `oc get pods -l app=web` | Lista pods del proyecto cuya etiqueta `app` sea `web`; `-l` aplica ese selector. Muestra nombres, estado y reinicios; una lista vacía puede indicar que la etiqueta no coincide. |
| `oc get pods --show-labels` | Lista pods y sus etiquetas; `--show-labels` añade la columna de etiquetas. Sirve para elegir el selector correcto sin asumirlo. |
| `oc rollout status deployment/web` | Consulta y sigue el estado del rollout del Deployment hasta que termine o se informe un error. Úsalo tras cambios de plantilla; el éxito indica que el controlador considera completo el rollout, no que la aplicación cumpla todos sus requisitos funcionales. |

## Readiness, liveness y startup

- **Readiness:** indica si el contenedor está listo para recibir tráfico. Si falla, el pod deja de estar listo y no se usa como endpoint disponible del servicio; no reinicia el contenedor por sí sola.
- **Liveness:** detecta una aplicación que sigue ejecutándose pero no está sana; si falla según el umbral configurado, el kubelet termina el contenedor y aplica la política de reinicio del pod.
- **Startup:** ayuda a aplicaciones de arranque lento; mientras no tenga éxito, retrasa las comprobaciones de liveness y readiness. Si falla repetidamente, el contenedor se termina y queda sujeto a la política de reinicio.

En este ejemplo, la aplicación debe escuchar en el puerto `8080` y responder correctamente a `/readyz` y `/healthz`; adapta ambos endpoints a los que realmente implemente. Una respuesta HTTP exitosa para la probe tiene código entre 200 y 399.

```bash
oc set probe deployment/web -c web --readiness \
  --get-url=http://:8080/readyz --initial-delay-seconds=5 \
  --period-seconds=10 --timeout-seconds=2 --failure-threshold=3

oc set probe deployment/web -c web --liveness \
  --get-url=http://:8080/healthz --initial-delay-seconds=15 \
  --period-seconds=10 --timeout-seconds=2 --failure-threshold=3

oc rollout status deployment/web
oc describe deployment web
```

`oc set probe` modifica la **plantilla de pod del Deployment**, no los pods existentes directamente. En el primer comando, `--readiness` selecciona el tipo de probe y `--get-url=http://:8080/readyz` configura una petición HTTP al puerto y ruta indicados en el pod; el host vacío hace que se use la IP del pod. `--initial-delay-seconds=5` espera cinco segundos antes de comprobar; `--period-seconds=10` fija el intervalo; `--timeout-seconds=2` el tiempo máximo por intento; y `--failure-threshold=3` exige tres fallos consecutivos para considerar fallida la probe. El segundo comando hace lo mismo para `--liveness`, usando `/healthz` y una espera inicial de 15 segundos. Ambos suelen informar que el recurso se actualizó; luego `oc rollout status` sigue la sustitución de pods y `oc describe deployment web` permite comprobar las probes configuradas. No presupongas que los nuevos pods están sanos solo por recibir confirmación del cambio.

Si hay un endpoint de arranque adecuado, se puede añadir, por ejemplo, `oc set probe deployment/web -c web --startup --get-url=http://:8080/healthz --period-seconds=10 --failure-threshold=30`. La ventana aproximada es de cinco minutos; ajusta los parámetros al comportamiento real. También existen probes TCP y de comando: consulta `oc set probe --help`. No uses un endpoint de readiness como liveness sin considerar si una dependencia externa temporal provocaría reinicios innecesarios.

En ese tercer comando, `--startup` selecciona la probe de arranque y el intervalo y umbral determinan cuántos intentos fallidos se toleran. Consulta `oc describe deployment web` y el estado del rollout para verificarla. La disponibilidad de `--startup` y sus opciones depende del cliente y de la versión del clúster.

Para investigar un fallo, identifica el pod con `oc get pods`, luego ejecuta `oc describe pod NOMBRE_DEL_POD` y `oc logs NOMBRE_DEL_POD -c web`; si el contenedor ya se reinició, prueba `oc logs NOMBRE_DEL_POD -c web --previous`. Revisa eventos, códigos HTTP, puerto, tiempos y conectividad. Para quitar una probe solo cuando sea apropiado: `oc set probe deployment/web -c web --readiness --remove`.

| Comando | Cuándo usarlo y qué esperar |
|---|---|
| `oc get pods` | Lista los pods del proyecto y permite obtener el nombre real y observar estados y reinicios antes de investigarlos. |
| `oc describe pod NOMBRE_DEL_POD` | Consulta un pod concreto; muestra condiciones, probes y eventos, como fallos de comprobación o de planificación. Sustituye el marcador por el nombre obtenido en la lista. |
| `oc logs NOMBRE_DEL_POD -c web` | Lee los registros del contenedor `web` del pod indicado; útil para correlacionar errores de la aplicación con los eventos. `-c` selecciona el contenedor. |
| `oc logs NOMBRE_DEL_POD -c web --previous` | `--previous` solicita los registros de la instancia anterior del contenedor, si existen; puede fallar si no hay una instancia previa disponible. |
| `oc set probe deployment/web -c web --readiness --remove` | `--remove` elimina la readiness probe seleccionada de la plantilla del Deployment, no solamente de un pod. Genera un nuevo rollout; comprueba el cambio con `oc describe deployment web` y el estado del rollout. |

## Requests y limits

Un **request** participa en la planificación del pod; un **limit** restringe el uso máximo del recurso según su mecanismo. `100m` de CPU equivale a 0,1 CPU y `128Mi` son mebibytes. La CPU puede limitarse mediante throttling; exceder el límite de memoria puede llevar a terminar el contenedor por falta de memoria. Cuotas y `LimitRange` del proyecto pueden rechazar o completar valores.

```bash
oc set resources deployment/web -c web \
  --requests=cpu=100m,memory=128Mi \
  --limits=cpu=500m,memory=256Mi
oc rollout status deployment/web
oc describe deployment web
```

`oc set resources` modifica las peticiones y límites de la plantilla del contenedor seleccionado. `--requests=cpu=100m,memory=128Mi` establece lo solicitado; `--limits=cpu=500m,memory=256Mi` establece los límites. Se informa la actualización del Deployment; `oc rollout status deployment/web` y `oc describe deployment web` permiten verificar respectivamente el rollout y los valores resultantes. Comprueba los pods reales porque una política de admisión puede afectar los recursos finales.

Son valores ilustrativos, no recomendaciones universales. Si un pod no se programa, consulta `oc describe pod NOMBRE_DEL_POD`, `oc get resourcequota` y `oc get limitrange` y revisa sus eventos.

`oc get resourcequota` lista las cuotas del proyecto, incluidas cantidades usadas y máximas; `oc get limitrange` lista los límites y valores predeterminados configurados para recursos del proyecto. Ninguno cambia el estado. Úsalos con los eventos del pod para distinguir restricciones de cuota de falta de capacidad u otras causas.

## Variables de entorno

```bash
oc set env deployment/web -c web APP_MODE=training LOG_LEVEL=info
oc set env deployment/web --list
oc set env deployment/web -c web LOG_LEVEL-
oc rollout status deployment/web
```

| Comando | Recurso, argumentos y efecto |
|---|---|
| `oc set env deployment/web -c web APP_MODE=training LOG_LEVEL=info` | Añade o actualiza las dos parejas `NOMBRE=valor` en la plantilla del contenedor `web`. Se informa la modificación y se inicia un rollout; úsalo para configuración no sensible. |
| `oc set env deployment/web --list` | Lista las definiciones de variables de los contenedores de la plantilla, sin modificarlas. Puede mostrar valores sensibles: evita compartir la salida sin revisarla. |
| `oc set env deployment/web -c web LOG_LEVEL-` | Elimina la definición de `LOG_LEVEL` de la plantilla del contenedor seleccionado; el guion final significa eliminación. Verifica con `--list` y espera el rollout. |
| `oc rollout status deployment/web` | Sigue el rollout de la plantilla actualizada; si no termina, consulta condiciones, eventos y registros antes de repetir cambios. |

El sufijo `-` elimina la variable indicada. Para configuración no sensible, si ya existe un ConfigMap apropiado, puedes importar sus claves con `oc set env deployment/web -c web --from=configmap/web-config`. Verifica su contenido y compatibilidad con los nombres de variables que espera la aplicación. Usa `Secret` y referencias apropiadas para datos sensibles; no escribas credenciales en comandos, manifiestos, notas ni salidas compartidas. Recuerda que listar variables puede mostrar valores sensibles.

En este último comando, `--from=configmap/web-config` identifica el ConfigMap `web-config` del proyecto y agrega referencias a sus claves como variables en la plantilla del contenedor `web`; el ConfigMap no se modifica. Confirma la definición con `oc set env deployment/web --list` y el rollout con `oc rollout status deployment/web`. La disponibilidad y el tratamiento de nombres de claves dependen de la versión del cliente; revisa `oc set env --help` y la salida.

## Otros ajustes y recuperación

```bash
# Cambia la cantidad deseada; respeta cuotas y capacidad del entorno.
oc scale deployment/web --replicas=2
oc get deployment web
oc rollout history deployment/web

# Inspecciona la imagen configurada y el avance.
oc get deployment web -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
oc rollout status deployment/web
```

| Comando | Recurso, argumentos y resultado |
|---|---|
| `oc scale deployment/web --replicas=2` | Cambia a dos las réplicas deseadas del Deployment; `--replicas` indica la cantidad. Úsalo para practicar escalado; no garantiza que ambas réplicas lleguen a estar listas. |
| `oc get deployment web` | Consulta de nuevo el Deployment para comparar réplicas deseadas, listas y disponibles; el ajuste puede tardar o verse afectado por un autoscaler. |
| `oc rollout history deployment/web` | Consulta las revisiones conservadas del Deployment. Úsalo antes de revertir para identificar el historial disponible; no cambia el recurso. |
| `oc get deployment web -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'` | Consulta el Deployment y selecciona las imágenes de todos los contenedores de su plantilla. `-o jsonpath=...` define el formato; `[*]` recorre los contenedores y `{"\n"}` añade un salto de línea. La salida muestra referencias configuradas, no prueba que cada pod las haya descargado. |
| `oc rollout status deployment/web` | Sigue el progreso del rollout actual y señala su finalización o error. |

Si un cambio de plantilla falla, revisa `oc rollout history deployment/web` y los eventos antes de considerar `oc rollout undo deployment/web`. La reversión modifica el recurso y puede deshacer cambios de plantilla posteriores: úsala únicamente en el laboratorio autorizado y comprueba después el resultado. Para cambiar la imagen explícitamente, usa `oc set image deployment/web web=REGISTRO/IMAGEN:ETIQUETA` sustituyendo la referencia por una imagen accesible y autorizada. Véase también la [guía de ImageStream](imagestreams.md).

`oc rollout undo deployment/web` restaura la plantilla de la revisión anterior disponible y desencadena un rollout; sin una revisión anterior puede fallar. Después, consulta estado e imagen. `oc set image deployment/web web=REGISTRO/IMAGEN:ETIQUETA` actualiza en la plantilla la imagen del contenedor `web`: la parte antes de `=` es el nombre del contenedor y la posterior es la referencia de imagen. El comando confirma el cambio de configuración, pero hay que verificar que el pod pueda descargarla y que el rollout termine.

## Referencias oficiales

- [Health checks, OpenShift 4.20](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/building_applications/application-health)
- [Documentación de OpenShift Container Platform: selecciona tu versión](https://docs.redhat.com/en/documentation/openshift_container_platform/)
- [Objetivos vigentes del examen EX280](https://www.redhat.com/en/services/training/red-hat-certified-openshift-administrator-exam)
