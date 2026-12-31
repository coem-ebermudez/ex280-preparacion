# Laboratorios prácticos

Usa esta sección para practicar objetivos del EX280 en un clúster autorizado. Completa las prácticas desde un estado conocido y verifica los resultados; el propósito no es copiar comandos, sino poder explicar qué cambió y cómo diagnosticar un fallo.

## Áreas de práctica

| Carpeta | Temas sugeridos |
|---|---|
| [`01-exploracion-y-diagnostico/`](01-exploracion-y-diagnostico/) | Navegación, proyectos, consulta de recursos, eventos, registros y diagnóstico |
| [`02-aplicaciones-y-red/`](02-aplicaciones-y-red/) | Despliegue, configuración, secretos, servicios, rutas, acceso externo y TLS |
| [`03-identidad-y-seguridad/`](03-identidad-y-seguridad/) | Usuarios, grupos, roles, permisos, cuentas de servicio y SCC |
| [`04-operaciones-del-cluster/`](04-operaciones-del-cluster/) | Cuotas, límites, operadores, tareas, planificación y escalado |
| [`playlist-ex280/`](playlist-ex280/README.md) | Cinco prácticas didácticas originales inspiradas en temas de vídeos EX280 |

Para cada ejercicio, crea un subdirectorio o archivo en el área correspondiente y parte de [`plantilla-lab.md`](plantilla-lab.md).

## Antes de ejecutar

1. Confirma que el clúster y el proyecto son de práctica y que tienes autorización para los cambios.
2. Registra la versión de OpenShift y las restricciones conocidas del entorno; no se presupone que todas las funciones estén disponibles.
3. No incluyas credenciales, tokens, kubeconfig ni claves privadas en archivos, historial de comandos o capturas.
4. Identifica el alcance de los recursos que modificarás y cómo limpiar los recursos temporales de forma segura.
5. Revisa la documentación oficial de la versión para comandos, APIs y comportamientos sensibles a versión.

## Criterio de finalización

Un laboratorio está completo cuando puedes describir el resultado esperado, ejecutar la tarea, verificarla de forma independiente, diagnosticar al menos un fallo razonable y limpiar lo creado cuando corresponda.
