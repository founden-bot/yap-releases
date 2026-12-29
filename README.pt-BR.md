# Yap: Ditado Offline e Transcrição Local de áudio para Mac, Windows, iPhone e Android (LGPD / Sigilo Profissional)

**Idiomas:** [English](README.md) · [Deutsch (DACH / DSGVO)](README.de.md) · **Português (Brasil & Portugal / LGPD)**

Segure uma tecla, fale e solte: o Yap digita o texto com pontuação diretamente no aplicativo em uso (Word, LibreOffice, prontuário eletrônico, sistemas jurídicos, e-mail, navegador, terminal ou IDE). No Mac e no Windows, o reconhecimento de fala roda 100% no seu próprio computador (NVIDIA Parakeet TDT v3 e Whisper), sem envio de áudio para a nuvem e sem reescrita por LLM externo. Funciona inclusive em Modo Avião.

## Como testar o ditado sem internet

Baixe o [Yap para Mac](https://yapapp.cc/pt/mac?utm_source=github&utm_medium=readme&utm_campaign=mac_offline_test&utm_content=release-pt-mac) ou o [Yap para Windows](https://yapapp.cc/pt/windows?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=release-pt-store). No Windows, você pode instalar a versão assinada pela Microsoft Store. Na primeira vez, espere o aplicativo terminar de baixar o modelo de reconhecimento de fala.

Desligue o Wi-Fi e desconecte o cabo de rede. Abra um documento vazio no TextEdit ou no Bloco de Notas. Mantenha **Fn** pressionada no Mac ou **Ctrl + Windows** no PC. Diga “A reunião ficou para sexta-feira às nove horas” e solte as teclas. Confira o texto antes de se reconectar.

## Gravações e preços em reais ou euros

- **Transcritor Local de áudio no Navegador (primeiros 60 min/arquivo grátis):** [yapapp.cc/pt/audio-to-text](https://yapapp.cc/pt/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=pt-br-dec2026&utm_content=transcriber) (MP3, WAV, M4A, MP4; exportação `.docx`, `.txt`, `.srt`, `.vtt`; identificação de falantes local no navegador).
- **Como verificar se a transcrição funciona offline:** [yapapp.cc/pt/offline-transcription](https://yapapp.cc/pt/offline-transcription?utm_source=github&utm_medium=readme&utm_campaign=pt-br-dec2026&utm_content=hub).
- **Licenças Individuais e para Equipes (checkout direto Stripe, sem criar conta antes):**
  - **Licença vitalícia Individual (pagamento único, sem assinatura):** R$ 549 até 7 de janeiro de 2027 (regular R$ 699; Europa 99 € / regular 129 €) em [yapapp.cc/pt/pricing#prepaid](https://yapapp.cc/pt/pricing?utm_source=github&utm_medium=readme&utm_campaign=pt-br-dec2026&utm_content=lifetime#prepaid)
  - **Plano Anual (10 dias grátis para testar):** R$ 279 no 1º ano, depois R$ 399/ano (mensal R$ 39,90; passe avulso de 1 mês R$ 52,90)
  - **Pacotes Vitalícios para Clínicas, Escritórios e Equipes (pagamento único, códigos transferíveis `YAP-XXXX`, reembolso em 30 dias para códigos não usados):** 3 assentos R$ 1.446 (267 €) · 5 assentos R$ 2.140 (395 €) · 10 assentos R$ 3.740 (690 €) em [yapapp.cc/pt/teams#order](https://yapapp.cc/pt/teams?utm_source=github&utm_medium=readme&utm_campaign=pt-br-dec2026&utm_content=teams#order)
  - **Licenças Anuais para Equipes:** a partir de R$ 319,20/assento/ano (mínimo de 3 assentos)

## Instalação (Windows, macOS e Ferramentas de Desenvolvedores)

| Plataforma | Comando / Link |
|---|---|
| **Windows 10/11 (x64 e ARM64)** | `winget install OMegaEnterprise.Yap` · `scoop bucket add yap https://github.com/founden-bot/scoop-bucket && scoop install yap/yap` · `choco install yap` · [Microsoft Store](https://apps.microsoft.com/detail/9N43FGHT4TWP) |
| **macOS (Apple Silicon M1+)** | `brew tap founden-bot/tap && brew install --cask founden-bot/tap/yap` · [Mac App Store](https://apps.apple.com/app/id6817714973) · [Setapp](https://setapp.com/apps/yap) |
| **CLI & MCP Server Local** | [founden-bot/yap-mcp](https://github.com/founden-bot/yap-mcp/blob/main/README.pt-BR.md) |

## Para Profissionais com Sigilo (LGPD Art. 11)

- **Médicos e Clínicas:** [yapapp.cc/pt/doctors](https://yapapp.cc/pt/doctors?utm_source=github&utm_medium=readme&utm_campaign=pt-br-dec2026) (compatível com Philips SpeechMike e vocabulário médico local)
- **Advogados e Escritórios:** [yapapp.cc/pt/lawyers](https://yapapp.cc/pt/lawyers?utm_source=github&utm_medium=readme&utm_campaign=pt-br-dec2026)
- **Equipes e Compras Corporativas (BRL / EUR):** [yapapp.cc/pt/teams](https://yapapp.cc/pt/teams?utm_source=github&utm_medium=readme&utm_campaign=pt-br-dec2026)
