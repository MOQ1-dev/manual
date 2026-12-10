# 7 - disclaimer

software provided as-is, under the Apache-2.0 (code) and CC BY 4.0 (docs) licenses, with no warranty. MOQ1 devices are wellness devices, not medical devices: they do not diagnose, treat or prevent any condition. builders are responsible for complying with the laws where their users are. MOQ1 does not receive or store their users' data.

## in a little more detail

**as-is.** the code is Apache-2.0 and this manual is CC BY 4.0. both come with no warranty: nobody promises they work for your case, and you use them at your own risk. every field in a device spec says how we know it (verified, community, vendor doc, unknown); nothing marked below verified has been proven on a real unit.

**wellness, not medical.** MOQ1 devices report wellness readings such as heart rate, steps, sleep and temperature. they are not medical devices. they do not diagnose, treat or prevent any condition, and they must not be sold or described as if they did. we do not cover blood pressure or blood glucose.

**builders are responsible for compliance.** if you build an app or product on MOQ1, you decide who the users are and where they live, and the rules of those places apply to you: privacy law, consumer law, product and radio rules, marketing claims. the compliance guide in the code repo is a starting point, not legal advice: [docs/compliance](https://github.com/MOQ1-dev/moq1/tree/main/docs/compliance).

**no user data with us.** MOQ1 does not receive or store the data of your users. see [8 - privacy](8%20-%20privacy.md).

## privacy rules a MOQ1 app starts with

**the strictest defaults.** every app made with the studio starts from these: sharing off, explicit opt-in consent, export and delete built in, minimum age 16, and data requests answered within 30 days.

**countries.** the studio's country picker applies the defaults of the countries you choose, silently; with several countries, the strictest values among them win. each country brings these rules (the pages are in the code repo):

- united states: [HIPAA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-hipaa.md), [FTC health breach notification rule](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-ftc-hbnr.md)
- california: the two above and [CCPA / CPRA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-california-ccpa-cpra.md)
- washington state: the first two and [my health my data act (MHMDA)](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-washington-mhmda.md)
- united kingdom: [UK GDPR and DPA 2018](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/eu-uk-gdpr.md)
- portugal, spain, france, germany: [EU GDPR](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/eu-uk-gdpr.md)
- canada: [PIPEDA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/canada-pipeda.md)
- australia: [Privacy Act 1988 and APPs](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/australia-privacy-act.md)
- brazil: [LGPD](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/brazil-lgpd.md); the notice must also be in pt-BR
- china: [PIPL](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/china-pipl.md); minimum age 14 and the notice must also be in zh-CN
- mexico, and any country without a checklist entry: the strictest defaults above

**templates for minors.** the school template is for minors: a parent or guardian consents first, no names and no individual ranking, class totals only, sharing off, and the strictest defaults whatever the country.

not legal advice; checked 2026-12-09. the builder is responsible for compliance.
