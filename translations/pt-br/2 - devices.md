<!-- manual-i18n: source="2 - devices.md" sha256="9cc66fcff60ae0bb5dccf2204f46a4ccac771a7bb31e9f6b40ceb8ddc2006b93" -->
_traduzido do inglês; se houver diferença, o inglês prevalece. [original em inglês](../../2%20-%20devices.md)_

# 2 - dispositivos

| dispositivo | tipo | twin | hardware real | pedido |
|---|---|---|---|---|
| `band-qc-01` | pulseira sem tela | pronto | em verificação esta semana | em breve |
| `ring-qc-01` | anel inteligente | pronto | ainda não verificado | em breve |
| óculos | óculos inteligentes | planejado | planejado | planejado |

## band-qc-01

sem tela, para o dia todo, bateria longa.

- **lê:** frequência cardíaca, HRV, SpO2, passos, sono, temperatura da pele, bateria
- **faz:** sincronização de horário, encontrar dispositivo
- **por dentro (especificação do fabricante, ainda não verificada):** nordic nRF54L15, sensor óptico goodix GH3026, sensor de movimento ST LSM6DSO

## ring-qc-01

mesma plataforma da pulseira. prova de que o segundo dispositivo de uma plataforma leva horas, não semanas. o twin dele já roda e fala a especificação inteira; nada foi verificado num anel real ainda, então construa primeiro em cima do twin.

## quer outro dispositivo?

[abra uma issue](https://github.com/MOQ1-dev/manual/issues/new?title=Device%3A%20&body=Device%20%28name%20or%20link%29%3A%20%0AWhat%20you%27d%20build%3A%20%0AUnits%20%281-5%2C%2010-200%2C%20500%2B%29%3A%20): o dispositivo, o que você construiria, quantas unidades.
