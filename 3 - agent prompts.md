# 3 - agent prompts

paste into any agent. write in your own language. (they point at the code repo, [github.com/MOQ1-dev/moq1](https://github.com/MOQ1-dev/moq1).)

**build an app**

```
read AGENTS.md in https://github.com/moq1-dev/moq1. start the band-qc-01 twin and
build an app that shows live heart rate and a workout summary. test a dropped
connection and low battery on the twin.
```

**rebrand the white-label app**

```
fork the MOQ1 white-label app for <web | android | ios>. rebrand it for <name> using
only brand.json. turn on the <gym | sleep | wellness> integration. show me on the twin.
```

**add the band to my existing app**

```
read docs/integrate in the MOQ1 repo. add band-qc-01 to this codebase with the MOQ1 SDK.
test against the twin through the MOQ1 MCP server. don't touch my login or data model.
```

**add a new device**

```
here is a vendor SDK. read the MOQ1 spec format and existing platforms. extend a
platform or write a new one. mark every field with its source. never invent a byte.
```

**verify a real device**

```
a real band-qc-01 is next to me. run MOQ1 verification, record 5 minutes for the
twin, and tell me which fields are now verified and which disagree with the spec.
```
