# ImageStream e ImageStreamTag

Un **ImageStream** agrupa referencias e información de imágenes bajo un nombre dentro de un proyecto. Un **ImageStreamTag** (`nombre:etiqueta`) identifica la imagen asociada actualmente a una etiqueta del stream. La etiqueta puede cambiar de imagen; el digest identifica contenido concreto. Un ImageStream no es la imagen ni garantiza que sus capas estén almacenadas en el registro integrado: la fuente puede ser un registro externo.

Una importación fallida o en curso puede dejar visible la última imagen importada correctamente. Consulta el estado y los eventos antes de asumir que una etiqueta refleja la versión más reciente.

- [Diagrama: relación entre registro, stream y tag](diagramas/imagestream-relaciones.md)
- [Diagrama: resolución y actualización de un Deployment](diagramas/imagestream-despliegue.md)

**Dependencia de versión:** comprueba el soporte y los detalles en la documentación de tu versión de OpenShift y con `oc ... --help`. Los ejemplos usan un `Deployment` de Kubernetes, no `DeploymentConfig`; sus triggers y comportamiento no son intercambiables. Verifica también los objetivos vigentes del examen.

En los ejemplos, `oc` es el cliente de OpenShift, `miapp` es un ImageStream de ejemplo, `v1` y `estable` son sus etiquetas, y `web` es el nombre tanto de un Deployment existente como de su contenedor. Sin `-n PROYECTO` se usa el proyecto activo. Las consultas y las opciones `--list` no cambian recursos; importar, etiquetar y modificar lookup, imagen o triggers sí pueden afectar despliegues. `oc ... --help` significa añadir `--help` al comando concreto, por ejemplo `oc import-image --help`: muestra la ayuda del cliente sin modificar el clúster.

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

| Comando | Recurso, uso y salida esperada |
|---|---|
| `oc project` | Consulta el proyecto seleccionado en el contexto del cliente. Compruébalo antes de importar o modificar imágenes: los nombres de stream se resuelven en el proyecto activo. |
| `oc get is` | Lista los ImageStreams del proyecto, normalmente con sus nombres, etiquetas y datos resumidos. Una lista vacía significa que no se encontraron streams accesibles en ese ámbito. |
| `oc get is miapp` | Consulta solo el ImageStream `miapp`, útil para confirmar que existe y ver su resumen. |
| `oc describe is miapp` | Muestra detalles del ImageStream, sus tags, historial y eventos disponibles. Úsalo para diagnosticar importaciones y cambios de tags. |
| `oc get istag` | Lista los ImageStreamTags disponibles en el proyecto según el servidor y los permisos. Consulta el nombre compuesto y la imagen asociada; el formato de tabla puede variar por versión. |
| `oc get istag miapp:v1` | Consulta el ImageStreamTag concreto `miapp:v1`; la salida identifica la imagen asociada, si existe. Úsalo para confirmar el tag antes de consumirlo. |
| `oc describe istag miapp:v1` | Muestra los detalles disponibles de ese ImageStreamTag y su imagen; sirve para inspeccionar metadatos y digest. La salida exacta depende de la versión y permisos. |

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

| Comando | Recurso, argumentos y efecto esperado |
|---|---|
| `oc import-image miapp:v1 --from=REGISTRO/IMAGEN:ETIQUETA --confirm` | Consulta el registro de origen y crea o actualiza el ImageStreamTag `miapp:v1`. `--from` proporciona la referencia externa; `--confirm` autoriza establecer o cambiar el origen de importación. Normalmente informa el resultado y la imagen; puede fallar por permisos, conectividad o referencia inexistente. Sustituye el marcador por una imagen real autorizada. |
| `oc describe is miapp` | Consulta el stream actualizado: revisa la fuente, el historial y posibles fallos de importación antes de confiar en el resultado. |
| `oc get istag miapp:v1 -o yaml` | Consulta el tag y lo muestra como YAML; `-o yaml` selecciona el formato de salida. Busca la referencia y el digest de la imagen importada. La forma exacta del objeto varía con la versión. |
| `oc tag miapp:v1 miapp:estable` | Etiqueta la imagen actualmente asociada a `miapp:v1` como `miapp:estable`; el primer argumento es el origen y el segundo el destino. Modifica el tag destino y confirma la operación; por defecto no mantiene una relación de actualización automática con el origen. |
| `oc get istag miapp:estable` | Consulta la etiqueta destino; compara su imagen/digest con la de `miapp:v1` para verificar el resultado inicial. |
| `oc import-image miapp:v1` | Solicita una nueva importación del origen ya configurado para ese tag. Úsalo para revisar manualmente el origen; inspecciona después el stream y su tag, porque un intento fallido puede dejar visible la imagen anterior. |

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

| Comando | Recurso, argumentos y efecto esperado |
|---|---|
| `oc set image-lookup miapp` | Activa la resolución local en el ImageStream `miapp` del proyecto (`spec.lookupPolicy.local`). Úsalo cuando referencias cortas a ese stream deban resolverse para los recursos aplicables; confirma el estado antes de usarlo. |
| `oc set image-lookup --list` | `--list` consulta y muestra el estado de lookup de los ImageStreams del proyecto, sin cambiarlos. Comprueba que `miapp` figure habilitado. |
| `oc set image-lookup deployment/web` | Alternativa que habilita la resolución en la plantilla del Deployment `web` mediante una anotación. Puede afectar otras referencias de imagen aplicables de la plantilla y provocar un rollout. |
| `oc set image-lookup deployment/web --list` | Consulta el estado de lookup del Deployment sin modificarlo. Úsalo para verificar la alternativa anterior. |
| `oc set image deployment/web web=miapp:v1` | Modifica la imagen en la plantilla del Deployment: `web=` selecciona el contenedor y `miapp:v1` es la referencia corta que resolver. El cambio inicia un rollout; confirma el efecto en los pods y su capacidad de descargar la imagen. |
| `oc rollout status deployment/web` | Sigue el rollout del Deployment hasta su finalización o error. La finalización no sustituye la comprobación funcional de la aplicación. |
| `oc describe deployment web` | Consulta la plantilla, condiciones y eventos del Deployment. Revisa la imagen configurada y los problemas asociados; consulta también los pods si necesitas ver la imagen efectiva. |
| `oc set image-lookup miapp --enabled=false` | Desactiva lookup en el ImageStream; `--enabled=false` cambia el valor a falso. Úsalo solo cuando no necesites esta resolución y vuelve a comprobar el estado. No elimina ni cambia el tag. |
| `oc set image-lookup deployment/web --enabled=false` | Desactiva la resolución configurada en ese Deployment. Puede generar un nuevo rollout; verifica la anotación, los pods y el estado. No altera la configuración de lookup del ImageStream. |

Las dos formas de habilitar resolución son alternativas, no es necesario usarlas juntas. La del recurso afecta las imágenes aplicables de ese recurso; examina la plantilla y las demás imágenes antes de activarla. Para deshabilitarlas, respectivamente, utiliza `oc set image-lookup miapp --enabled=false` o `oc set image-lookup deployment/web --enabled=false`. La resolución y el acceso efectivo a las imágenes dependen también del proyecto, permisos y configuración del registro.

## Actualización automática: trigger explícito

Para que un cambio posterior del ImageStreamTag actualice la imagen de un `Deployment` existente, configura explícitamente un trigger de imagen para el contenedor correcto:

```bash
oc set triggers deployment/web --from-image=miapp:v1 -c web
oc set triggers deployment/web
oc describe deployment web
```

`oc set triggers deployment/web --from-image=miapp:v1 -c web` configura en el Deployment una anotación de trigger de imagen: `--from-image=miapp:v1` selecciona el ImageStreamTag de origen y `-c web` el contenedor que se actualizará. La confirmación del comando demuestra que se cambió la configuración, no que ya haya llegado una nueva imagen. `oc set triggers deployment/web`, sin opciones de modificación, consulta los triggers configurados; `oc describe deployment web` muestra la plantilla y condiciones. Úsalos juntos para comprobar el recurso antes de cambiar el tag.

Cuando el tag cambia, el trigger puede actualizar la imagen del contenedor y causar un nuevo rollout. Habilitar `image-lookup` **no** equivale a activar este trigger. Confirma la actualización con `oc rollout status deployment/web`, los eventos y la imagen de la plantilla; si hay un problema, revisa la importación, los permisos y el estado del trigger. En un flujo automatizado evita cambios manuales que compitan con el controlador. Retira el trigger solo si corresponde: `oc set triggers deployment/web --from-image=miapp:v1 -c web --remove`.

En la retirada, `--remove` elimina del Deployment el trigger identificado por el tag de `--from-image` y el contenedor `-c`; no elimina el ImageStreamTag ni revierte la imagen ya desplegada. Comprueba la lista con `oc set triggers deployment/web`. La lógica y la representación de triggers dependen del tipo de recurso y de la versión; las referencias siguientes describen las versiones indicadas.

## Referencias oficiales

- [API de imágenes, OpenShift 4.20](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/image_apis/image-apis)
- [Resolución de ImageStreams en recursos Kubernetes, OpenShift 4.18](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/images/using-imagestreams-with-kube-resources)
- [Triggers por cambios de ImageStream, OpenShift 4.16](https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/images/triggering-updates-on-imagestream-changes)
- [Configuración de ImageStreams, OpenShift 4.20](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/postinstallation_configuration/post-install-image-config)
- [Documentación de OpenShift: selecciona tu versión](https://docs.redhat.com/en/documentation/openshift_container_platform/)
