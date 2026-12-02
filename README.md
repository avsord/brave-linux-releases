# Brave Linux para Android — releases

Binários do **Brave Linux v2** (navegador Brave de desktop rodando num tablet Android, sem Termux):

| Release | Conteúdo |
|---|---|
| `canais` | `canal-estavel.json` e `canal-experimental.json` + `.sig` (ECDSA P-256). O app só aceita manifesto com assinatura válida. |
| `app-<versionCode>` | APK + `fontes-app-<vc>.tar.gz` (código-fonte completo do APK, GPLv3) + `SHA256SUMS` |
| `base-<versão>` | Sistema base Debian bookworm arm64 (sem o Brave) + lista exata dos pacotes (`pacotes-base-*.txt`) + `SHA256SUMS` |

**Brave:** não é redistribuído aqui. O app baixa o `.deb` oficial do repositório apt da Brave (`brave-browser-apt-release.s3.brave.com`) e confere o SHA-256 fixado no manifesto assinado.
**Widevine:** baixado pelo próprio Brave pelo mecanismo oficial (component updater); não é redistribuído.

## Licenças e código-fonte
- APK: contém o servidor X do [termux-x11](https://github.com/termux/termux-x11) (GPLv3), logo o APK inteiro é GPLv3; o código-fonte correspondente acompanha cada release `app-*`.
- Base: pacotes Debian sem modificação, exceto a glibc (correção de syscalls para o seccomp do Android, script incluído nas fontes do app). Fontes de cada pacote/versão listado em `pacotes-base-*.txt`: <https://snapshot.debian.org/> e <https://sources.debian.org/>; fontes da glibc e do pulseaudio modificados/empacotados: nas fontes do app (`ferramentas/`).
- pulseaudio (LGPL/GPL), patchelf (GPLv3): pacotes Debian bookworm, mesma regra acima.
