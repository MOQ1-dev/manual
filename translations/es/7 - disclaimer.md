<!-- manual-i18n: source="7 - disclaimer.md" sha256="77782bc3616985a3e5c37492525004850c0c17f1d20119c93890d20e12eaca49" -->
_traducido del inglés; si difieren, prevalece el inglés. [original en inglés](../../7%20-%20disclaimer.md)_

# 7 - aviso legal

software entregado tal cual, bajo las licencias Apache-2.0 (código) y CC BY 4.0 (documentos), sin garantía alguna. los dispositivos MOQ1 son dispositivos de bienestar, no dispositivos médicos: no diagnostican, tratan ni previenen ninguna condición. los desarrolladores son responsables de cumplir las leyes de los lugares donde están sus usuarios. MOQ1 no recibe ni almacena los datos de sus usuarios.

## un poco más en detalle

**tal cual.** el código es Apache-2.0 y este manual es CC BY 4.0. ambos vienen sin garantía: nadie promete que funcionen para tu caso, y los usas bajo tu propio riesgo. cada campo de la spec de un dispositivo dice cómo lo sabemos (verificado, comunidad, documento del fabricante, desconocido); nada marcado por debajo de verificado se ha probado en una unidad real.

**bienestar, no médico.** los dispositivos MOQ1 reportan lecturas de bienestar como frecuencia cardíaca, pasos, sueño y temperatura. no son dispositivos médicos. no diagnostican, tratan ni previenen ninguna condición, y no deben venderse ni describirse como si lo hicieran. no cubrimos presión arterial ni glucosa en sangre.

**los desarrolladores son responsables del cumplimiento.** si construyes una app o un producto sobre MOQ1, tú decides quiénes son los usuarios y dónde viven, y las reglas de esos lugares se aplican a ti: ley de privacidad, ley del consumidor, reglas de producto y de radio, afirmaciones de marketing. la guía de cumplimiento del repo del código es un punto de partida, no asesoría legal: [docs/compliance](https://github.com/MOQ1-dev/moq1/tree/main/docs/compliance).

**ningún dato de usuarios con nosotros.** MOQ1 no recibe ni almacena los datos de tus usuarios. ver [8 - privacidad](8%20-%20privacy.md).

## reglas de privacidad con las que empieza una app MOQ1

**los valores más estrictos.** toda app hecha en el studio parte de estos: compartir desactivado, consentimiento explícito, exportar y borrar incluidos, edad mínima 16 y solicitudes sobre datos respondidas en 30 días.

**países.** el selector de países del studio aplica, en silencio, los valores de los países elegidos; con varios países, valen los más estrictos entre ellos. cada país trae estas reglas (las páginas están en el repo del código):

- estados unidos: [HIPAA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-hipaa.md), [FTC health breach notification rule](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-ftc-hbnr.md)
- california: las dos anteriores y [CCPA / CPRA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-california-ccpa-cpra.md)
- estado de washington: las dos primeras y [my health my data act (MHMDA)](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-washington-mhmda.md)
- reino unido: [UK GDPR y DPA 2018](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/eu-uk-gdpr.md)
- portugal, españa, francia, alemania: [EU GDPR](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/eu-uk-gdpr.md)
- canadá: [PIPEDA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/canada-pipeda.md)
- australia: [Privacy Act 1988 y APPs](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/australia-privacy-act.md)
- brasil: [LGPD](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/brazil-lgpd.md); el aviso también debe estar en pt-BR
- china: [PIPL](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/china-pipl.md); edad mínima 14 y el aviso también debe estar en zh-CN
- méxico, y cualquier país sin entrada en la lista: los valores más estrictos de arriba

**plantillas para menores.** la plantilla de escuela es para menores: primero consiente una madre, un padre o un tutor, sin nombres ni clasificación individual, solo totales de la clase, compartir desactivado y los valores más estrictos en cualquier país.

no es asesoría legal; revisado el 2026-12-09. quien construye la app responde del cumplimiento.
