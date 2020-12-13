# Conventional Commit

Actualmente GIT es estándar de facto en la industria informática para ejercer el control de versiones del código fuente de un sistema. 

Un concepto clave en GIT son los __"commits"__, estos representan una instantánea del estado actual de nuestro código. Todo commit debe llevar asociado un mensaje, se recomienda que dicho mensaje sea lo suficientemente descriptivo como para resumir los cambios que contiene.

### A continuación se muestra un listado de varios commits y sus mensajes asociados

```bash
09a906c get date params
5f477b9 calculate totalTime
5802aeb fix bug
49c77f1 workday details
48e5437 remove dead code
dad56c0 create event component
```

Trabajar con git nos permite registrar todos y cada uno de los cambios realizados en un proyecto. En consecuencia es muy sencillo obtener un historial de los cambios producidos y mantener un registro de las distintas versiones del código fuente de un sistema.

## Conventional Commit

Git es una herramienta que nos permite trabajar de forma individual y colaborativa. Normalmente en un proyecto real no trabaja un único desarrollador en la codificación de un sistema informático, normalmente van a existir varias desarrolladores.

No seguir un estándar a la hora de escribir los mensajes de un commit es un problema común del trabajo colaborativo. Debido a que cada persona tiene una forma particular de describir los commits, se acaba obteniendo un historial de cambios con una estructura inconsistente. En consecuencia, esta práctica degenera la calidad del código ya que es mas difícil de comprender los cambios generados. (MANTENIBILIDAD)

Por otro lado seguir un estándar a la hora de describir un commit es muy útil tanto para las personas como para las máquinas. Si los commits siempre van a estar descritos de forma estandarizada, se pueden generar herramientas que automaticen acciones basándose en la estructura de los commits. Como por ejemplo herramientas de análisis del histórico de cambios, cambios automáticos en ficheros control de versiones, etc.

### Para evitar estos problemas se ha propuesto utilizar el estándar de conventional commits:
 