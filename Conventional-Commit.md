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

### Para evitar estos problemas se ha propuesto utilizar el estándar de conventional commits.

https://www.conventionalcommits.org/en/v1.0.0/

Todos los commit deben de adaptarse a la siguiente estructura:

```
<type>[optional scope]: <description>
<BLANK LINE>
[optional body]
<BLANK LINE>
[optional footer(s)]
```

### Type

Debe ser uno de los siguientes:
* ci: Representa un cambio en los archivos de configuración de CI
* docs: Representa una incorporación de documentación
* feat: Representa una nueva característica
* fix: Representa una corrección de un bug
* perf: Representa un cambio que mejora el rendimiento
* refactor: Representa un cambio que no corrige un error ni agrega una función
* styles: Representa un cambiosque no afectan el significado del código (espacios en blanco, formato, ... )
* test: Representa un cambio que añade o corrige un test

 ### Scope

El alcance debe ser el nombre del paquete o conjunto del clases afectadas

### Description

Resumen descriptivo de los cambios realizados

### Body
El cuerpo debe incluir la motivación para realizar el cambios y un resumen de los cambios realizados

### Footer
El pie de página debe contener la referencia a al issue de github.
También debe añadir información detallada de cualquier cambio que rompa la retro compatibilidad con versiones anteriores(BREAKING-CHANGE).