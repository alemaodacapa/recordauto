<p align="center"><img src="docs/icon.svg" width="120" alt="RecordAuto"></p>

<h1 align="center">🔴 RecordAuto</h1>
<p align="center"><strong>Gravador de áudio interno para Android</strong><br>Capture o som. Salve em WAV. Sem gravar vídeo.</p>

<p align="center">
  <img alt="Android" src="https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Java" src="https://img.shields.io/badge/Java-17-orange">
  <img alt="WAV" src="https://img.shields.io/badge/WAV-192%20kbps-red">
  <img alt="PWA" src="https://img.shields.io/badge/PWA-Web-5A0FC8?logo=pwa">
  <img alt="Build" src="https://github.com/alemaodacapa/recordauto/actions/workflows/apk.yml/badge.svg">
  <img alt="Versão" src="https://img.shields.io/github/v/release/alemaodacapa/recordauto">
  <img alt="Downloads" src="https://img.shields.io/github/downloads/alemaodacapa/recordauto/total">
  <img alt="Commits" src="https://img.shields.io/github/commit-activity/m/alemaodacapa/recordauto">
</p>

<p align="center">
  <a href="https://github.com/alemaodacapa/recordauto/releases/download/v1.0.0/RecordAuto.apk"><img alt="Baixar APK" src="https://img.shields.io/badge/BAIXAR-APK-3DDC84?style=for-the-badge&logo=android&logoColor=white"></a>
  <a href="https://github.com/alemaodacapa/recordauto/releases/download/v1.0.0/RecordAuto.aab"><img alt="Baixar AAB" src="https://img.shields.io/badge/BAIXAR-AAB-2563EB?style=for-the-badge&logo=googleplay&logoColor=white"></a>
</p>

<p align="center"><a href="https://github.com/alemaodacapa/recordauto/releases">Versões</a> • <a href="docs/">Código PWA</a> • <a href="https://github.com/alemaodacapa/recordauto/actions">Compilação</a> • <a href="https://github.com/alemaodacapa/recordauto/issues">Suporte</a> • <a href="https://fitowaylabs.com.br">Fitowaylabs</a></p>

---

<h3 align="center">Versão 1.0.0</h3>

## 🎧 Sobre o projeto

O **RecordAuto** é um gravador de áudio interno desenvolvido para Android, inspirado na praticidade dos controles flutuantes de gravadores de tela como o Mobizen. Seu objetivo é capturar o áudio de aplicativos compatíveis, sem salvar vídeo e sem utilizar a entrada do microfone.

O aplicativo utiliza as APIs oficiais MediaProjection e AudioPlaybackCapture, com autorização explícita do usuário. As gravações são armazenadas localmente, sem depender de servidores externos.

## 📆 Funcionalidades

- [x] Captura de áudio interno de aplicativos compatíveis.
- [x] Controle flutuante REC / STOP, movimentável sobre outros aplicativos.
- [x] Exportação WAV PCM de 192 kbps.
- [x] Modo de alta fidelidade estéreo.
- [x] Notificação durante a gravação.
- [x] Armazenamento local em Music/RecordAuto.
- [x] Versão Android nativa em Java.
- [x] Compilação automatizada de APK e AAB.
- [x] Código PWA com tema claro e escuro, reprodução e exportação WAV.
- [ ] Validação completa em dispositivos físicos.
- [ ] Publicação na Google Play.

## 📱 Download e instalação

| Arquivo | Finalidade |
| --- | --- |
| [RecordAuto.apk](https://github.com/alemaodacapa/recordauto/releases/download/v1.0.0/RecordAuto.apk) | Instalação manual no Android |
| [RecordAuto.aab](https://github.com/alemaodacapa/recordauto/releases/download/v1.0.0/RecordAuto.aab) | Pacote de desenvolvimento para distribuição |
| [Código-fonte](https://github.com/alemaodacapa/recordauto/archive/refs/heads/main.zip) | Desenvolvimento e personalização |

1. Baixe o APK pela seção Releases.
2. Abra o arquivo no celular e, se solicitado, autorize a instalação por essa origem.
3. Abra o RecordAuto e conceda as permissões solicitadas.
4. Ative o botão flutuante e toque em REC.
5. Autorize a captura de tela pelo Android, reproduza o áudio desejado e toque em STOP.
6. Localize o arquivo WAV em Music/RecordAuto no gerenciador de arquivos.

> O APK da versão inicial é assinado em modo de desenvolvimento. O AAB não é diretamente instalável e necessita de assinatura de produção apropriada para distribuição pela Google Play.

## 🎚️ Especificações de áudio

| Configuração | Padrão | Alta fidelidade |
| --- | --- | --- |
| Formato | WAV PCM | WAV PCM |
| Taxa de amostragem | 12.000 Hz | 48.000 Hz |
| Profundidade | 16 bits | 16 bits |
| Canais | Mono | Estéreo |
| Taxa de bits | 192 kbps | 1.536 kbps |
| Espaço por minuto (aprox.) | 1,44 MB | 11,52 MB |

## 🌐 Progressive Web App (PWA)

A versão web está na pasta `docs/` e inclui manifesto, service worker, interface responsiva, reprodução de áudio e exportação WAV.

Para publicar no GitHub Pages, abra **Settings → Pages**, selecione **Deploy from a branch**, branch **main**, pasta **/docs**, e salve. Após a publicação, o endereço previsto é https://alemaodacapa.github.io/recordauto/.

> A captura web depende de HTTPS e do suporte do navegador a getDisplayMedia com áudio. No Android, o navegador pode não fornecer áudio interno nem permitir sobreposição sobre outros aplicativos. Para essas funções, utilize o APK nativo. A ativação do Pages e a compatibilidade do PWA ainda precisam ser verificadas.

## 🖥️ Desenvolvimento e compilação

Requisitos: JDK 17, Android SDK 35, Gradle 8.9 e Android Gradle Plugin 8.7.3.

```bash
git clone https://github.com/alemaodacapa/recordauto.git
cd recordauto
gradle assembleDebug bundleDebug
```

Os arquivos são gerados em:

```text
app/build/outputs/apk/debug/app-debug.apk
app/build/outputs/bundle/debug/app-debug.aab
```

A compilação também pode ser executada pela aba [Actions](https://github.com/alemaodacapa/recordauto/actions). O workflow publica os binários na seção Releases quando todas as etapas são concluídas.

## 📂 Estrutura do projeto

```text
recordauto/
├── .github/workflows/apk.yml
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/br/com/recordauto/
│       │   ├── MainActivity.java
│       │   ├── BubbleService.java
│       │   └── RecorderService.java
│       └── res/drawable/logo.xml
├── docs/
│   ├── index.html
│   ├── app.js
│   ├── capture.js
│   ├── manifest.webmanifest
│   ├── icon.svg
│   └── sw.js
├── build.gradle
├── settings.gradle
└── README.md
```

## 🔐 Privacidade e compatibilidade

- A versão nativa utiliza a permissão RECORD_AUDIO exigida pelo Android para captura de reprodução, mas não seleciona o microfone como fonte.
- A captura depende de autorização do usuário e das políticas de cada aplicativo.
- Conteúdo protegido ou aplicativos que bloqueiam a captura podem produzir silêncio.
- Não há integração de envio de gravações para servidores no código atual.
- Utilize o aplicativo somente para conteúdos que você tem autorização para gravar.
- A compilação bem-sucedida não substitui testes em aparelhos reais.

## 🤝 Contribuições

Sugestões, correções e relatos de incompatibilidade são bem-vindos na seção [Issues](https://github.com/alemaodacapa/recordauto/issues). Informe o modelo do aparelho, a versão do Android e os passos para reproduzir o problema, sem anexar informações pessoais.

## 👨‍💻 Desenvolvedor

**Fitowaylabs — Alemaodacapa**

[![GitHub](https://img.shields.io/badge/GitHub-alemaodacapa-181717?logo=github)](https://github.com/alemaodacapa)
[![Website](https://img.shields.io/badge/Website-Fitowaylabs-2563EB)](https://fitowaylabs.com.br)

A disponibilidade pública do código não implica uma licença de redistribuição específica. Consulte o mantenedor sobre condições de reutilização.

---

<p align="center">Desenvolvido por <a href="https://fitowaylabs.com.br">Fitowaylabs</a> • Brasil 🇧🇷</p>
<p align="center">🎙️ RecordAuto — Grave somente o que importa.</p>
