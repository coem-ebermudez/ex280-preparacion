# ImageStream e ImageStreamTag

Un **ImageStream** agrupa referencias e información de imágenes bajo un nombre dentro de un proyecto. Un **ImageStreamTag** (`nombre:etiqueta`) identifica la imagen asociada actualmente a una etiqueta del stream. La etiqueta puede cambiar de imagen; el digest identifica contenido concreto. Un ImageStream no es la imagen ni garantiza que sus capas estén almacenadas en el registro integrado: la fuente puede ser un registro externo.

Una importación fallida o en curso puede dejar visible la última imagen importada correctamente. Consulta el estado y los eventos antes de asumir que una etiqueta refleja la versión más reciente.

- [Diagrama: relación entre registro, stream y tag](diagramas/imagestream-relaciones.md)
- [Diagrama: resolución y actualización de un Deployment](diagramas/imagestream-despliegue.md)

**Dependencia de versión:** comprueba el soporte y los detalles en la documentación de tu versión de OpenShift y con `oc ... --help`. Los ejemplos usan un `Deployment` de Kubernetes, no `DeploymentConfig`; sus triggers y comportamiento no son intercambiables. Verifica también los objetivos vigentes del examen.

## Consultar streams y etiquetas

En el proyecto de práctica activo:

```bash
oc project
oc get is
oc get is miapp
oc describe is miapp
oc get istag
oc get istag miapp:v1
oc describe istag miapp:v1
```

`is` abrevia `imagestream`; `istag` abrevia `imagestreamtag`. `miapp` y `v1` son nombres de ejemplo. Si no existen, las consultas individuales devolverán un error. No confundas la etiqueta del registro de origen con la etiqueta del ImageStream: pueden tener nombres distintos.

## Importar y etiquetar

Usa una imagen accesible y autorizada, con los permisos de registro necesarios ya configurados por los medios seguros de tu entorno. Sustituye `REGISTRO/IMAGEN:ETIQUETA` por su referencia real; el ejemplo crea o actualiza el stream y la etiqueta en el proyecto activo.

```bash
oc import-image miapp:v1 --from=REGISTRO/IMAGEN:ETIQUETA --confirm
oc describe is miapp
oc get istag miapp:v1 -o yaml

# Crea otra etiqueta en el mismo stream a partir de la imagen actual de v1.
oc tag miapp:v1 miapp:estable
oc get istag miapp:estable
```

La etiqueta `estable` no debe entenderse como una suscripción automática a futuros cambios de `v1`. Para volver a consultar el origen configurado, usa `oc import-image miapp:v1` y comprueba el resultado. La importación periódica es una configuración explícita, no se presupone activa; consulta la documentación de tu versión antes de habilitarla.

## Resolución local con `oc set image-lookup`

La resolución local permite que una referencia corta como `miapp:v1` se interprete como ImageStreamTag del proyecto, en lugar de tratarla simplemente como una referencia externa. La resolución requiere una etiqueta existente y la configuración correspondiente; no cambia el origen ni crea un trigger automático de actualización.

```bash
# Habilita la resolución local para el ImageStream en el proyecto activo.
oc set image-lookup miapp
oc set image-lookup --list

# Alternativa: habilita la búsqueda para las imágenes de un recurso concreto.
oc set image-lookup deployment/web
oc set image-lookup deployment/web --list

# Cuando ya existe deployment/web con el contenedor web:
oc set image deployment/web web=miapp:v1
oc rollout status deployment/web
oc describe deployment web
```

Las dos formas de habilitar resolución son alternativas, no es necesario usarlas juntas. La del recurso afecta las imágenes aplicables de ese recurso; examina la plantilla y las demás imágenes antes de activarla. Para deshabilitarlas, respectivamente, utiliza `oc set image-lookup miapp --enabled=false` o `oc set image-lookup deployment/web --enabled=false`. La resolución y el acceso efectivo a las imágenes dependen también del proyecto, permisos y configuración del registro.

## Actualización automática: trigger explícito

Para que un cambio posterior del ImageStreamTag actualice la imagen de un `Deployment` existente, configura explícitamente un trigger de imagen para el contenedor correcto:

```bash
oc set triggers deployment/web --from-image=miapp:v1 -c web
oc set triggers deployment/web
oc describe deployment web
```

Cuando el tag cambia, el trigger puede actualizar la imagen del contenedor y causar un nuevo rollout. Habilitar `image-lookup` **no** equivale a activar este trigger. Confirma la actualización con `oc rollout status deployment/web`, los eventos y la imagen de la plantilla; si hay un problema, revisa la importación, los permisos y el estado del trigger. En un flujo automatizado evita cambios manuales que compitan con el controlador. Retira el trigger solo si corresponde: `oc set triggers deployment/web --from-image=miapp:v1 -c web --remove`.

## Referencias oficiales

- [API de imágenes, OpenShift 4.20](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/image_apis/image-apis)
- [Resolución de ImageStreams en recursos Kubernetes, OpenShift 4.18](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/images/using-imagestreams-with-kube-resources)
- [Triggers por cambios de ImageStream, OpenShift 4.16](https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/images/triggering-updates-on-imagestream-changes)
- [Configuración de ImageStreams, OpenShift 4.20](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/postinstallation_configuration/post-install-image-config)
- [Documentación de OpenShift: selecciona tu versión](https://docs.redhat.com/en/documentation/openshift_container_platform/)
