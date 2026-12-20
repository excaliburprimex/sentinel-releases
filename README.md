# SENTINEL — instaladores

Este repositório existe **só para distribuir os instaladores** do SENTINEL Desktop e os metadados de atualização.
O código-fonte do SENTINEL é privado e **não** está aqui.

## Baixar

➡️ **[Versão mais recente](https://github.com/excaliburprimex/sentinel-releases/releases/latest)**

| Arquivo | Para quê |
|---|---|
| `SENTINEL-Setup-x64.exe` | Instalador para Windows 10/11 (x64), instala só para o seu usuário (sem administrador) |
| `SENTINEL-x64.msi` | Pacote MSI para instalação gerenciada |
| `SHA256SUMS.txt` | Checksums SHA-256 para conferir os arquivos |
| `latest.json` + `*.sig` | Manifesto e assinaturas usados pela atualização automática (assinatura verificada pelo app antes de instalar) |

## Verificar o download

```powershell
Get-FileHash .\SENTINEL-Setup-x64.exe -Algorithm SHA256
```
Compare com a linha correspondente em `SHA256SUMS.txt` da mesma versão.

## Aviso do Windows SmartScreen

O aplicativo ainda não tem assinatura de código (Authenticode). Na primeira execução o Windows pode mostrar
“O Windows protegeu o computador”. Depois de conferir o SHA-256: **Mais informações → Executar assim mesmo**.

## Dados

Seus dados ficam na sua conta SENTINEL e, neste computador, em `%LOCALAPPDATA%\com.sentinel.desktop`. Atualizar ou
reinstalar não apaga esses dados.
