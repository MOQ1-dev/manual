<!-- manual-i18n: source="2 - devices.md" sha256="9cc66fcff60ae0bb5dccf2204f46a4ccac771a7bb31e9f6b40ceb8ddc2006b93" -->
_traducido del inglés; si difieren, prevalece el inglés. [original en inglés](../../2%20-%20devices.md)_

# 2 - dispositivos

| dispositivo | tipo | gemelo | hardware real | pedido |
|---|---|---|---|---|
| `band-qc-01` | banda sin pantalla | listo | verificando esta semana | pronto |
| `ring-qc-01` | anillo inteligente | listo | aún sin verificar | pronto |
| gafas | gafas inteligentes | planeado | planeado | planeado |

## band-qc-01

sin pantalla, para todo el día, batería larga.

- **lee:** frecuencia cardíaca, HRV, SpO2, pasos, sueño, temperatura de la piel, batería
- **hace:** sincronización de hora, encontrar dispositivo
- **por dentro (especificación del fabricante, aún sin verificar):** nordic nRF54L15, sensor óptico goodix GH3026, sensor de movimiento ST LSM6DSO

## ring-qc-01

misma plataforma que la banda. prueba de que el segundo dispositivo de una plataforma toma horas, no semanas. su gemelo ya funciona y habla toda la especificación; todavía no hay nada verificado en un anillo real, así que construye primero contra el gemelo.

## ¿quieres otro dispositivo?

[abre un issue](https://github.com/MOQ1-dev/manual/issues/new?title=Device%3A%20&body=Device%20%28name%20or%20link%29%3A%20%0AWhat%20you%27d%20build%3A%20%0AUnits%20%281-5%2C%2010-200%2C%20500%2B%29%3A%20): el dispositivo, qué construirías, cuántas unidades.
