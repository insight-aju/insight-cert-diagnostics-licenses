# Atualizações do INSIGHT CertDiagnostics

Este diretório documenta o canal público de atualização do **INSIGHT CertDiagnostics**.

Os binários de atualização não são armazenados diretamente nesta pasta. Eles são publicados como **GitHub Releases** neste mesmo repositório, junto com o arquivo `update-manifest.json` assinado digitalmente.

## Fluxo

1. O Gerenciador de Licenças INSIGHT gera o instalador global da nova versão.
2. O SHA-256 do instalador é calculado.
3. O `update-manifest.json` é assinado com a chave privada mantida exclusivamente pela INSIGHT.
4. O Gerenciador publica uma GitHub Release neste repositório com dois assets:
   - `Setup_Diagnostico_Certificados_INSIGHT_vX.Y.Z.exe`
   - `update-manifest.json`
5. O CertDiagnostics consulta a release mais recente, valida a assinatura do manifesto, confere o SHA-256 e somente então aplica a atualização.

## Segurança

- A chave privada nunca é publicada.
- O aplicativo distribuído contém apenas a chave pública.
- O perfil/licença do cliente permanece local em `client-profile.json` e não é substituído por atualizações globais.
- Um instalador cujo SHA-256 não corresponda ao manifesto assinado é rejeitado.

## API usada pelos clientes

`https://api.github.com/repos/insight-aju/insight-cert-diagnostics-licenses/releases/latest`
