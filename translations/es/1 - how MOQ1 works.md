<!-- manual-i18n: source="1 - how MOQ1 works.md" sha256="bba12e0baf208a8eeef46942917a484303f429af217cee1b7cd84dde2030d5af" -->
_traducido del inglés; si difieren, prevalece el inglés. [original en inglés](../../1%20-%20how%20MOQ1%20works.md)_

# 1 - cómo funciona MOQ1

```
spec → twin → your agent builds → 1 unit → pilot → production
```

**spec.** un archivo por dispositivo, `device.yaml`: cada comando y cada respuesta, con ejemplos en hex. cada campo dice cómo lo sabemos: verificado en hardware, comunidad, documento del fabricante o desconocido. nunca adivinamos un byte.

**plataforma.** dispositivos de distintas fábricas suelen compartir chip y protocolo. escribimos la plataforma una vez; cada dispositivo añade solo lo que cambia.

**gemelo.** habla los bytes exactos del dispositivo, incluidos los días malos: conexiones caídas, batería baja, banda fuera de la muñeca.

**tu agente.** cualquier agente. `AGENTS.md`, una CLI con `--json` en cada comando y un servidor MCP.

**unidad real.** el mismo código. pasa del gemelo al hardware con un solo interruptor.

**app de marca blanca.** web, android, ios. funciona con todos los dispositivos. haz un fork, cambia un archivo, publícala con tu marca.

**lo que no hacemos:** afirmaciones médicas (ni presión arterial ni glucosa), dependencia de proveedor, precios ocultos.

**aviso legal.** el software se entrega tal cual, sin garantía; los dispositivos MOQ1 son dispositivos de bienestar, no dispositivos médicos; los desarrolladores son responsables de las leyes de los lugares donde están sus usuarios, y MOQ1 no recibe ni almacena los datos de sus usuarios. ver [7 - aviso legal](7%20-%20disclaimer.md).
