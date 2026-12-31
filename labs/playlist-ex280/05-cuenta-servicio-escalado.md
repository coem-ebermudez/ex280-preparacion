# 5. Cuenta de servicio y escalado

[Vídeo](https://www.youtube.com/watch?v=Y0JHWqvkRcc) · [Índice y límites de evidencia](README.md)

**Verificado:** el título indexado menciona cuentas de servicio, escalado y autoscaling. **Inferido:** los nombres, recursos, valores y solución son una práctica original; no se verificó la transcripción ni el vídeo.

## Enunciado y requisitos

En el proyecto de prueba `ex280-escalado`, asigna una cuenta `web-lector` a un Deployment `web` con contenedor `web`. Permite a esa cuenta consultar pods del proyecto con el ClusterRole `view`; escala manualmente a dos réplicas y crea un HPA con mínimo 2, máximo 4 y objetivo de CPU del 70 %.

**Finalización:** los pods nuevos usan la cuenta indicada, el binding tiene el sujeto correcto, hay dos réplicas listas y el HPA observa métricas válidas. El cambio automático de réplicas depende de carga y disponibilidad de métricas.

Requiere un Deployment de práctica existente con selector `app=web`, permisos para gestionarlo y conceder `view`, capacidad para cuatro pods y API de métricas funcional. El ejemplo usa `autoscaling/v2`; comprueba su disponibilidad para tu versión. No imprimas ni guardes tokens de la cuenta.

Antes de modificar el Deployment, registra sus valores originales de cuenta de servicio, request de CPU y réplicas. Confirma que aún no exista un HPA llamado `web` ni otro HPA que controle el mismo Deployment; no sobrescribas recursos existentes.

## Solución

```bash
oc create serviceaccount web-lector -n ex280-escalado
oc create rolebinding lectura-web --clusterrole=view \
  --serviceaccount=ex280-escalado:web-lector -n ex280-escalado
oc set serviceaccount deployment/web web-lector -n ex280-escalado
oc rollout status deployment/web -n ex280-escalado --timeout=180s
```

`create serviceaccount` crea la identidad de carga; el RoleBinding le concede `view` solo en ese proyecto. `set serviceaccount` cambia la plantilla del Deployment para usarla y provoca un rollout. No concede permisos automáticamente; `view` es un ejemplo de rol integrado que debe evaluarse frente al mínimo requerido.

```bash
oc set resources deployment/web -c web --requests=cpu=100m -n ex280-escalado
oc rollout status deployment/web -n ex280-escalado --timeout=180s
oc scale deployment/web --replicas=2 -n ex280-escalado
oc rollout status deployment/web -n ex280-escalado --timeout=180s
```

El request de CPU proporciona la base para la utilización porcentual. El escalado modifica el número deseado de réplicas; comprueba el estado antes de habilitar el HPA. Cada contenedor relevante debe tener request de CPU para que el HPA calcule la utilización.

```bash
oc apply -f - <<'EOF'
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
  namespace: ex280-escalado
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 4
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
EOF
```

`apply` crea el HPA; su controlador ajusta el Deployment según CPU promedio relativa a los requests. No es equivalente al autoscaling de nodos. Una vez activo, el HPA puede sobrescribir el escalado manual.

## Verificación

```bash
oc get pods -l app=web -n ex280-escalado -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.serviceAccountName}{"\n"}{end}'
oc describe rolebinding lectura-web -n ex280-escalado
oc get deployment web -n ex280-escalado
oc get hpa web -n ex280-escalado
oc describe hpa web -n ex280-escalado
```

Cada pod nuevo debe indicar `web-lector`; el binding debe referirse a esa cuenta, y el Deployment mostrar dos réplicas disponibles. En el HPA, revisa métrica actual, objetivo, mínimo, máximo y condiciones. `<unknown>` o errores en eventos indican una métrica no disponible o requests ausentes; espera la recolección y revisa la API de métricas. No generes carga excesiva en un entorno compartido.

Si tu identidad administrativa tiene permiso de impersonación, comprueba la autorización efectiva sin obtener un token:

```bash
oc auth can-i list pods -n ex280-escalado --as=system:serviceaccount:ex280-escalado:web-lector
```

El resultado esperado es `yes`. `--as` solicita evaluar como esa cuenta; un error de impersonación no significa necesariamente que falte el permiso de la cuenta. Otros bindings pueden concederle permisos adicionales.

## Limpieza opcional

En un Deployment preexistente, registra antes sus valores originales de cuenta, CPU y réplicas. Después de verificar que el HPA y binding son de este laboratorio:

```bash
oc delete hpa web -n ex280-escalado
oc delete rolebinding lectura-web -n ex280-escalado
```

Restaura manualmente los valores originales de la plantilla y de réplicas antes de eliminar la cuenta. Solo cuando ningún pod la utilice, ejecuta `oc delete serviceaccount web-lector -n ex280-escalado`. Si no conoces los valores originales, no sobrescribas el Deployment.

[Cuentas de servicio oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/authentication_and_authorization/understanding-and-creating-service-accounts) · [API HPA oficial](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/autoscale_apis/horizontalpodautoscaler-autoscaling-v2)
