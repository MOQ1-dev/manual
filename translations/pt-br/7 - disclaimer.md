<!-- manual-i18n: source="7 - disclaimer.md" sha256="77782bc3616985a3e5c37492525004850c0c17f1d20119c93890d20e12eaca49" -->
_traduzido do inglês; se houver diferença, o inglês prevalece. [original em inglês](../../7%20-%20disclaimer.md)_

# 7 - aviso legal

software fornecido como está, sob as licenças Apache-2.0 (código) e CC BY 4.0 (documentação), sem garantia. os dispositivos MOQ1 são dispositivos de bem-estar, não dispositivos médicos: não diagnosticam, tratam nem previnem nenhuma condição. quem constrói é responsável por cumprir as leis dos lugares onde estão seus usuários. o MOQ1 não recebe nem armazena os dados dos usuários deles.

## com um pouco mais de detalhe

**como está.** o código é Apache-2.0 e este manual é CC BY 4.0. ambos vêm sem garantia: ninguém promete que funcionem para o seu caso, e você os usa por sua conta e risco. cada campo de uma spec de dispositivo diz como sabemos aquilo (verificado, comunidade, documento do fabricante, desconhecido); nada marcado abaixo de verificado foi comprovado em uma unidade real.

**bem-estar, não médico.** os dispositivos MOQ1 informam leituras de bem-estar, como frequência cardíaca, passos, sono e temperatura. não são dispositivos médicos. não diagnosticam, tratam nem previnem nenhuma condição, e não devem ser vendidos nem descritos como se o fizessem. não tratamos de pressão arterial nem de glicose no sangue.

**quem constrói é responsável pela conformidade.** se você constrói um app ou produto sobre o MOQ1, é você quem decide quem são os usuários e onde moram, e as regras desses lugares valem para você: lei de privacidade, lei do consumidor, regras de produto e de rádio, alegações de marketing. o guia de conformidade no repositório do código é um ponto de partida, não aconselhamento jurídico: [docs/compliance](https://github.com/MOQ1-dev/moq1/tree/main/docs/compliance).

**nenhum dado de usuário conosco.** o MOQ1 não recebe nem armazena os dados dos seus usuários. veja [8 - privacidade](8%20-%20privacy.md).

## regras de privacidade com que um app MOQ1 começa

**os padrões mais rígidos.** todo app feito no studio parte destes: compartilhamento desligado, consentimento explícito, exportar e apagar incluídos, idade mínima 16 e pedidos sobre dados respondidos em até 30 dias.

**países.** o seletor de países do studio aplica, em silêncio, os padrões dos países escolhidos; com vários países, valem os valores mais rígidos entre eles. cada país traz estas regras (as páginas estão no repositório do código):

- estados unidos: [HIPAA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-hipaa.md), [FTC health breach notification rule](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-ftc-hbnr.md)
- califórnia: as duas acima e [CCPA / CPRA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-california-ccpa-cpra.md)
- estado de washington: as duas primeiras e [my health my data act (MHMDA)](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-washington-mhmda.md)
- reino unido: [UK GDPR e DPA 2018](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/eu-uk-gdpr.md)
- portugal, espanha, frança, alemanha: [EU GDPR](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/eu-uk-gdpr.md)
- canadá: [PIPEDA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/canada-pipeda.md)
- austrália: [Privacy Act 1988 e APPs](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/australia-privacy-act.md)
- brasil: [LGPD](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/brazil-lgpd.md); o aviso também precisa estar em pt-BR
- china: [PIPL](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/china-pipl.md); idade mínima 14 e o aviso também precisa estar em zh-CN
- méxico, e qualquer país sem entrada no checklist: os padrões mais rígidos acima

**modelos para menores.** o modelo de escola é para menores: um responsável consente primeiro, sem nomes e sem ranking individual, só totais da turma, compartilhamento desligado e os padrões mais rígidos em qualquer país.

não é aconselhamento jurídico; verificado em 2026-12-09. quem constrói o app responde pela conformidade.
