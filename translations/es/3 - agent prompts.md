<!-- manual-i18n: source="3 - agent prompts.md" sha256="75d7f291dee867a550b81c93646e43637f5b651b597629b0d2ac5a3cbebc38c1" -->
_traducido del inglés; si difieren, prevalece el inglés. [original en inglés](../../3%20-%20agent%20prompts.md)_

# 3 - prompts para agentes

pégalos en cualquier agente. escribe en tu propio idioma. (apuntan al repo del código, [github.com/MOQ1-dev/moq1](https://github.com/MOQ1-dev/moq1).)

**construir una app**

```
lee AGENTS.md en https://github.com/moq1-dev/moq1. inicia el gemelo de band-qc-01 y
construye una app que muestre la frecuencia cardíaca en vivo y un resumen de
entrenamiento. prueba una conexión caída y batería baja en el gemelo.
```

**cambiar la marca de la app de marca blanca**

```
haz un fork de la app de marca blanca de MOQ1 para <web | android | ios>. cámbiale la marca a <nombre> usando
solo brand.json. activa la integración <gym | sleep | wellness>. muéstramelo en el gemelo.
```

**añadir la banda a mi app existente**

```
lee docs/integrate en el repo de MOQ1. añade band-qc-01 a este código con el SDK de MOQ1.
prueba contra el gemelo a través del servidor MCP de MOQ1. no toques mi login ni mi modelo de datos.
```

**añadir un dispositivo nuevo**

```
aquí hay un SDK del fabricante. lee el formato de spec de MOQ1 y las plataformas existentes. extiende una
plataforma o escribe una nueva. marca cada campo con su fuente. nunca inventes un byte.
```

**verificar un dispositivo real**

```
tengo un band-qc-01 real a mi lado. ejecuta la verificación de MOQ1, graba 5 minutos para el
gemelo y dime qué campos quedan verificados y cuáles no coinciden con la spec.
```
