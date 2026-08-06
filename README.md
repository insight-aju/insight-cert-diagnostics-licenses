# INSIGHT CertDiagnostics — Licenças

Repositório público de validação de licenças do **Diagnóstico de Certificados INSIGHT**.

Este repositório contém somente documentos de licença assinados digitalmente e informações técnicas sem dados pessoais sensíveis.

## Estrutura

```text
licenses/
  INSIGHT-LIC-<codigo>.json
schema/
  license-schema.json
```

## Segurança

- A chave privada de assinatura permanece exclusivamente com a INSIGHT.
- O aplicativo distribuído contém somente a chave pública.
- Alterar manualmente um arquivo de licença invalida sua assinatura.
- Não publicar CPF, CNPJ, e-mail pessoal, senha, token ou chave privada.

## Política inicial

- Validade padrão: 30 dias.
- Tolerância offline: 3 dias após a última validação online confiável.
- Situações aceitas: `active`, `suspended` e `revoked`.
- Produto: `insight-cert-diagnostics`.

Suporte: insight.aju@gmail.com
