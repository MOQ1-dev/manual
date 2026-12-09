<!-- manual-i18n: source="8 - Privacy.md" sha256="cd2affa7118b546d29a6a18c1432bb7d1d39ed7d040cc8c387c955fba4db1c97" -->
_traduzido do inglês; se houver diferença, o inglês prevalece. [original em inglês](../8%20-%20Privacy.md)_

# 8 - privacidade

**os dados ficam no dispositivo por padrão.** as leituras de uma pulseira ou anel vão para o app, e o app as mantém no celular do usuário ou no navegador dele. nada é enviado ao MOQ1.

**o que você testa no playground e no app hospedado fica no seu navegador.** os dois rodam o twin dentro da página. guardam algumas coisas no armazenamento local do seu dispositivo: treinos, noites de sono, configurações e entregas de webhook que falharam, mantidas até serem reenviadas ou até você apagá-las. nada é enviado ao MOQ1. webhooks só saem se quem constrói os configurar, e só para o endereço de quem constrói.

**o MOQ1 não mantém servidor para dados de apps.** não existe conta MOQ1, nem sincronização na nuvem, nem upload. não recebemos, não armazenamos nem vemos os dados que os seus usuários produzem.

**o site.** a porta de entrada do MOQ1 são alguns arquivos estáticos. não define cookies, não guarda nada no armazenamento do navegador, não carrega scripts externos e não roda nenhuma análise própria; a política de segurança dele só deixa carregar os próprios arquivos. como em qualquer site, o servidor que entrega os arquivos pode manter registros comuns de requisições; não os usamos para seguir pessoas.

**se você envia dados para outro lugar, eles são seus.** um app construído sobre o MOQ1 pode ser configurado para enviar leituras a outro lugar, por exemplo um webhook, um backend ou uma plataforma de saúde. se você fizer isso, é responsável por esses dados: avise os seus usuários, peça consentimento quando a lei exigir, proteja-os e apague-os quando pedido. veja [7 - aviso legal](7%20-%20Disclaimer.md) e o guia de conformidade no repositório do código: [docs/compliance](https://github.com/MOQ1-dev/moq1/tree/main/docs/compliance).
