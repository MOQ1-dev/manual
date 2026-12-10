<!-- manual-i18n: source="8 - privacy.md" sha256="dd10d2980daca82b16de5e0f90189f2fc2d803476e09af02b04a2cdf3df59b85" -->
_traducido del inglés; si difieren, prevalece el inglés. [original en inglés](../../8%20-%20privacy.md)_

# 8 - privacidad

**los datos se quedan en el dispositivo por defecto.** las lecturas de una banda o un anillo van a la app, y la app las guarda en el teléfono del usuario o en su navegador. no se envía nada a MOQ1.

**lo que pruebas en el playground y en la app alojada se queda en tu navegador.** ambos ejecutan el gemelo dentro de la página. guardan algunas cosas en el almacenamiento local de tu dispositivo: entrenamientos, noches de sueño, ajustes y entregas de webhook que fallaron, guardadas hasta que se reintenten o las borres. no se envía nada a MOQ1. los webhooks salen solo si el desarrollador los configura, y solo hacia la dirección del propio desarrollador.

**MOQ1 no tiene ningún servidor para datos de apps.** no hay cuenta MOQ1, ni sincronización en la nube, ni subida de datos. no recibimos, almacenamos ni vemos los datos que producen tus usuarios.

**el sitio web.** la puerta de entrada de MOQ1 son unos pocos archivos estáticos. no define cookies, no guarda nada en el almacenamiento del navegador, no carga scripts externos y no ejecuta analítica propia; su política de seguridad solo le permite cargar sus propios archivos. como cualquier sitio web, el host que sirve los archivos puede guardar registros normales de solicitudes; no los usamos para seguir a las personas.

**si envías datos a otro lugar, son tuyos.** una app construida sobre MOQ1 puede configurarse para enviar lecturas a otro lugar, por ejemplo un webhook, un backend o una plataforma de salud. si lo haces, eres responsable de esos datos: avisa a tus usuarios, pide consentimiento donde la ley lo exija, protégelos y bórralos cuando te lo pidan. ver [7 - aviso legal](7%20-%20disclaimer.md) y la guía de cumplimiento del repo del código: [docs/compliance](https://github.com/MOQ1-dev/moq1/tree/main/docs/compliance).
