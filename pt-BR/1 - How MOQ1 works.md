<!-- manual-i18n: source="1 - How MOQ1 works.md" sha256="50731e4f905770bcc3a1e213c357b3b431712e43784c2f1dd141e84b9845b8ff" -->
_traduzido do inglês; se houver diferença, o inglês prevalece. [original em inglês](../1%20-%20How%20MOQ1%20works.md)_

# 1 - como o MOQ1 funciona

```
spec → twin → seu agente constrói → 1 unidade → piloto → produção
```

**spec.** um arquivo por dispositivo, `device.yaml`: todo comando e toda resposta, com exemplos em hex. cada campo diz como sabemos aquilo: verificado no hardware, comunidade, documento do fabricante ou desconhecido. nunca chutamos um byte.

**plataforma.** dispositivos de fábricas diferentes costumam compartilhar um chip e um protocolo. escrevemos a plataforma uma vez; cada dispositivo acrescenta só o que muda.

**twin.** fala exatamente os bytes do dispositivo, inclusive nos dias ruins: conexões que caem, bateria baixa, pulseira fora do pulso.

**seu agente.** qualquer agente. `AGENTS.md`, uma CLI com `--json` em todo comando e um servidor MCP.

**unidade real.** o mesmo código. passe do twin para o hardware com um único interruptor.

**app white-label.** web, android, ios. funciona com todos os dispositivos. faça um fork, mude um arquivo, lance com a sua marca.

**o que não fazemos:** alegações médicas (nada de pressão arterial, nada de glicose), dependência de fornecedor, preços escondidos.

**aviso legal.** o software é fornecido como está, sem garantia; os dispositivos MOQ1 são dispositivos de bem-estar, não dispositivos médicos; quem constrói é responsável pelas leis dos lugares onde estão seus usuários; e o MOQ1 não recebe nem armazena os dados dos usuários deles. veja [7 - aviso legal](7%20-%20Disclaimer.md).
