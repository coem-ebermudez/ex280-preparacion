# Preparación para Red Hat EX280

Guía de estudio y espacio de trabajo para preparar el examen práctico **EX280**, centrado en administrar Red Hat OpenShift Container Platform. El objetivo es practicar tareas de administración de forma repetible, entender cómo verificar el estado del clúster y resolver problemas sin depender de una lista de comandos memorizada.

> **Importante:** el temario, los nombres oficiales y las tecnologías disponibles pueden cambiar entre versiones del examen y de OpenShift. Esta guía es un punto de partida, no sustituye los objetivos publicados por Red Hat para la convocatoria a la que te presentarás. Compruébalos antes de estudiar y vuelve a revisarlos al comenzar la preparación.

## Alcance del examen

Red Hat describe EX280 como una evaluación de las habilidades necesarias para crear, configurar y administrar una plataforma de aplicaciones basada en OpenShift. Los objetivos oficiales incluyen, entre otros:

- Administrar OpenShift desde la consola web y `oc`; examinar recursos, eventos, alertas, registros y el estado del clúster; solucionar problemas comunes.
- Crear y administrar proyectos y aplicaciones, incluidas implementaciones desde imágenes, plantillas, Helm y Kustomize; trabajar con configuraciones, secretos, servicios, réplicas y acceso externo.
- Administrar usuarios, grupos, autenticación, permisos y seguridad de red; configurar rutas, tráfico TLS y acceso a aplicaciones.
- Configurar cuotas y requisitos de recursos de proyectos, operadores, cuentas de servicio y controles de seguridad; ejecutar aplicaciones privilegiadas cuando corresponda.
- Crear tareas puntuales y programadas; administrar aspectos de operaciones del clúster, como planificación de pods y escalado.

La lista es orientativa y está resumida. Confirma la redacción y el alcance exactos en la [página oficial del examen EX280](https://www.redhat.com/en/services/training/red-hat-certified-openshift-administrator-exam). **Los detalles de objetivos, interfaz, comandos y APIs que dependan de una versión deben verificarse en esa página y en la documentación de la versión del clúster de práctica.**

## Plan de estudio sugerido

Plan flexible de seis semanas; ajusta el ritmo a tu experiencia y disponibilidad. Cada semana combina lectura, práctica y una comprobación sin consultar apuntes.

| Semana | Enfoque | Evidencia de dominio |
|---|---|---|
| 1 | Fundamentos de OpenShift, consola, `oc`, proyectos, recursos, eventos y registros | Explorar un proyecto y explicar el estado de sus recursos y pods |
| 2 | Despliegue de aplicaciones, imágenes, configuración, secretos, servicios, rutas y Kustomize/Helm | Desplegar una aplicación y verificar su configuración y acceso |
| 3 | Identidad, autenticación, usuarios, grupos, roles y permisos | Asignar permisos mínimos y comprobar el acceso efectivo |
| 4 | Redes, rutas, TLS, seguridad de aplicaciones, cuentas de servicio y SCC | Diagnosticar un fallo de conectividad o permisos con evidencia |
| 5 | Recursos de proyectos, cuotas, operadores, tareas, planificación y escalado | Aplicar límites y gestionar cargas de trabajo de manera controlada |
| 6 | Repaso integrado y simulacros prácticos con tiempo | Completar tareas de varias áreas, validar resultados y revisar errores |

### Rutina para cada sesión

1. Elige un objetivo del temario oficial y anota qué resultado observable demostraría que lo dominas.
2. Lee la documentación correspondiente a la versión de OpenShift disponible en tu entorno de práctica.
3. Repite una práctica desde un estado conocido; usa la consola y `oc` cuando resulte pertinente.
4. Verifica el resultado con consultas de recursos, eventos y registros; no des por terminada una tarea solo porque un comando no mostró error.
5. Registra los errores, su causa y el método de recuperación en `docs/notas/`.
6. Al final de la semana, vuelve a hacer las prácticas sin apuntes y marca los objetivos que todavía requieren repaso.

## Estructura del repositorio

```text
.
├── README.md
├── docs/
│   └── notas/
│       ├── README.md
│       └── plantilla-tema.md
└── labs/
    ├── README.md
    ├── plantilla-lab.md
    ├── 01-exploracion-y-diagnostico/
    ├── 02-aplicaciones-y-red/
    ├── 03-identidad-y-seguridad/
    └── 04-operaciones-del-cluster/
```

Consulta las [instrucciones para notas](docs/notas/README.md) y la [guía de laboratorios](labs/README.md) para añadir material.

### Guías prácticas

- [Despliegues: probes, recursos, variables y ajustes](docs/notas/despliegues-openshift.md)
- [ImageStream e ImageStreamTag](docs/notas/imagestreams.md)
- [Prácticas originales inspiradas en la lista de vídeos EX280](labs/playlist-ex280/README.md)

Cada práctica incluye teoría, un diagrama descargable, criterios verificables, solución comentada, diagnóstico y limpieza.

## Entorno y seguridad

- Usa únicamente un clúster de práctica al que tengas autorización y sigue sus instrucciones de acceso.
- No guardes contraseñas, tokens, kubeconfig, claves privadas ni otros secretos en este repositorio. Usa marcadores como `<token-de-prueba>` en ejemplos.
- No se presupone una versión, topología, proveedor ni acceso concreto. Antes de ejecutar una práctica, identifica qué versión y capacidades ofrece el entorno.
- Evita cambios de ámbito de clúster si el laboratorio no los requiere. Limpia los recursos de prueba que hayas creado cuando sea seguro hacerlo.

## Referencias oficiales

- [Examen EX280 y objetivos](https://www.redhat.com/en/services/training/red-hat-certified-openshift-administrator-exam)
- [Documentación de Red Hat OpenShift Container Platform](https://docs.redhat.com/en/documentation/openshift_container_platform/)
