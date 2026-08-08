# INSIGHT CertDiagnostics

Repositório público de controle do **Diagnóstico de Certificados INSIGHT**.

Este repositório centraliza as informações públicas necessárias para o funcionamento do produto, sem armazenar código-fonte privado, chaves privadas, senhas, tokens ou dados pessoais sensíveis.

## Estrutura

```text
licenses/
  INSIGHT-LIC-<codigo>.json

schema/
  license-schema.json
  update-manifest-schema.json

updates/
  README.md

GitHub Releases
  Setup_Diagnostico_Certificados_INSIGHT_vX.Y.Z.exe
  update-manifest.json
```

## Licenciamento

- Cada licença é um documento JSON assinado digitalmente.
- A chave privada de assinatura permanece exclusivamente com a INSIGHT.
- O aplicativo distribuído contém somente a chave pública.
- Alterar manualmente um arquivo de licença invalida sua assinatura.
- Validade padrão: 30 dias.
- Tolerância offline: 3 dias após a última validação online confiável.
- Situações aceitas: `active`, `suspended` e `revoked`.
- Produto: `insight-cert-diagnostics`.

## Atualizações

As atualizações oficiais também usam este mesmo repositório.

O Gerenciador de Licenças INSIGHT publica cada nova versão como uma **GitHub Release** contendo:

- o Setup global da nova versão;
- `update-manifest.json` assinado digitalmente.

Antes de instalar uma atualização, o CertDiagnostics:

1. consulta a release mais recente;
2. valida a assinatura do manifesto;
3. confere o SHA-256 do instalador;
4. somente então permite a atualização.

A identidade/licença do cliente fica localmente em `client-profile.json` e é preservada durante atualizações globais.

API pública da release mais recente:

`https://api.github.com/repos/insight-aju/insight-cert-diagnostics-licenses/releases/latest`

## Segurança

Não publicar neste repositório:

- chave privada;
- senha da chave privada;
- token GitHub;
- CPF/CNPJ desnecessário;
- e-mail pessoal;
- credenciais de clientes;
- código-fonte privado do CertDiagnostics.

Suporte: insight.aju@gmail.com
