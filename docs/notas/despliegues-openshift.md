# Despliegues en OpenShift: guía práctica

Estos ejemplos usan un `Deployment` de Kubernetes llamado `web` con un contenedor también llamado `web`, ya existente en el proyecto activo. Usa solo un proyecto de práctica autorizado. Sustituye nombres, rutas y valores por los de tu aplicación; no se supone que el clúster o la imagen ya existan. Los cambios de plantilla crean nuevas réplicas y pueden interrumpir la aplicación.

**Dependencia de versión:** comprueba los objetivos vigentes de EX280 y la documentación de tu versión de OpenShift. Esta guía se centra en `Deployment` (`apps/v1`), no en `DeploymentConfig` (`dc`), que tiene mecanismos de despliegue y triggers distintos. Verifica las opciones con `oc set probe --help`, `oc set resources --help` y `oc rollout --help` en el cliente que uses.

## Inspección inicial

```bash
oc project
oc get deployment web
oc describe deployment web
oc get pods -l app=web
oc rollout status deployment/web
```

El selector `app=web` es solo un ejemplo: comprueba las etiquetas reales con `oc get pods --show-labels`. Para seleccionar el proyecto usa `oc project NOMBRE_DEL_PROYECTO`; confirma primero que es el entorno correcto.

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

Si hay un endpoint de arranque adecuado, se puede añadir, por ejemplo, `oc set probe deployment/web -c web --startup --get-url=http://:8080/healthz --period-seconds=10 --failure-threshold=30`. La ventana aproximada es de cinco minutos; ajusta los parámetros al comportamiento real. También existen probes TCP y de comando: consulta `oc set probe --help`. No uses un endpoint de readiness como liveness sin considerar si una dependencia externa temporal provocaría reinicios innecesarios.

Para investigar un fallo, identifica el pod con `oc get pods`, luego ejecuta `oc describe pod NOMBRE_DEL_POD` y `oc logs NOMBRE_DEL_POD -c web`; si el contenedor ya se reinició, prueba `oc logs NOMBRE_DEL_POD -c web --previous`. Revisa eventos, códigos HTTP, puerto, tiempos y conectividad. Para quitar una probe solo cuando sea apropiado: `oc set probe deployment/web -c web --readiness --remove`.

## Requests y limits

Un **request** participa en la planificación del pod; un **limit** restringe el uso máximo del recurso según su mecanismo. `100m` de CPU equivale a 0,1 CPU y `128Mi` son mebibytes. La CPU puede limitarse mediante throttling; exceder el límite de memoria puede llevar a terminar el contenedor por falta de memoria. Cuotas y `LimitRange` del proyecto pueden rechazar o completar valores.

```bash
oc set resources deployment/web -c web \
  --requests=cpu=100m,memory=128Mi \
  --limits=cpu=500m,memory=256Mi
oc rollout status deployment/web
oc describe deployment web
```

Son valores ilustrativos, no recomendaciones universales. Si un pod no se programa, consulta `oc describe pod NOMBRE_DEL_POD`, `oc get resourcequota` y `oc get limitrange` y revisa sus eventos.

## Variables de entorno

```bash
oc set env deployment/web -c web APP_MODE=training LOG_LEVEL=info
oc set env deployment/web --list
oc set env deployment/web -c web LOG_LEVEL-
oc rollout status deployment/web
```

El sufijo `-` elimina la variable indicada. Para configuración no sensible, si ya existe un ConfigMap apropiado, puedes importar sus claves con `oc set env deployment/web -c web --from=configmap/web-config`. Verifica su contenido y compatibilidad con los nombres de variables que espera la aplicación. Usa `Secret` y referencias apropiadas para datos sensibles; no escribas credenciales en comandos, manifiestos, notas ni salidas compartidas. Recuerda que listar variables puede mostrar valores sensibles.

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

Si un cambio de plantilla falla, revisa `oc rollout history deployment/web` y los eventos antes de considerar `oc rollout undo deployment/web`. La reversión modifica el recurso y puede deshacer cambios de plantilla posteriores: úsala únicamente en el laboratorio autorizado y comprueba después el resultado. Para cambiar la imagen explícitamente, usa `oc set image deployment/web web=REGISTRO/IMAGEN:ETIQUETA` sustituyendo la referencia por una imagen accesible y autorizada. Véase también la [guía de ImageStream](imagestreams.md).

## Referencias oficiales

- [Health checks, OpenShift 4.20](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/building_applications/application-health)
- [Documentación de OpenShift Container Platform: selecciona tu versión](https://docs.redhat.com/en/documentation/openshift_container_platform/)
- [Objetivos vigentes del examen EX280](https://www.redhat.com/en/services/training/red-hat-certified-openshift-administrator-exam)
