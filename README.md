# Skyline-Dimm

<p align="center">
  <img src="https://raw.githubusercontent.com/dimmstz/Skyline-Dimm/main/dist/qt_themes/default/icons/256x256/eden.png" alt="Eden" width="160">
</p>

<p align="center">
  <strong>Build Android ARM64 do Eden com integração e ajustes mantidos pelo projeto Skyline-Dimm.</strong>
</p>

<p align="center">
  <a href="https://github.com/dimmstz/Skyline-Dimm/actions/workflows/android-m23-release.yml"><img src="https://github.com/dimmstz/Skyline-Dimm/actions/workflows/android-m23-release.yml/badge.svg?branch=main" alt="Android M23 Release"></a>
  <a href="https://img.shields.io/github/v/release/dimmstz/Skyline-Dimm?include_prereleases"><img src="https://img.shields.io/github/v/release/dimmstz/Skyline-Dimm?include_prereleases" alt="Latest release"></a>
</p>

Skyline-Dimm acompanha o código do [Eden Emulator](https://git.eden-emu.dev/eden-emu/eden) e mantém uma linha de compilação Android direcionada a dispositivos ARM64. O projeto não é uma distribuição oficial do Eden.

## Plataforma de destino

- Android ARM64 (arm64-v8a).
- Variante Android Legacy, com minSdk 29 (Android 10).
- Dispositivo de referência para testes: Samsung Galaxy M23 (SM-M236B, Snapdragon 750G / Adreno 619).
- A compatibilidade e o desempenho variam conforme o jogo, driver gráfico, versão do Android e configuração do aparelho.

## Integrações mantidas pelo projeto

- Importação/substituição de prod.keys pela interface do aplicativo.
- Workflow automatizado que clona o Eden com submódulos, aplica o patch Android do projeto e compila APK/AAB.
- Validação do manifesto, pacote, ABI ARM64, alinhamento e assinatura do APK.
- Registro do commit upstream utilizado em cada execução.

## Downloads

- **APK:** instale diretamente em um dispositivo Android compatível.
- **AAB:** pacote de distribuição Android; não é instalável diretamente como um APK comum.
- [Releases](https://github.com/dimmstz/Skyline-Dimm/releases)
- [Builds e artefatos do Actions](https://github.com/dimmstz/Skyline-Dimm/actions/workflows/android-m23-release.yml)

Os builds de CI podem usar a chave de depuração do projeto quando não há uma chave de assinatura de distribuição configurada. Nesse caso, não são atualizações assinadas com a mesma chave de outras distribuições do Eden.

## Compilação

O workflow Android M23 Release usa Java 17, Android SDK 36, NDK 30.0.16248370 e CMake 3.31.6. A saída Android é limitada a ARM64 e à variante Legacy.

Para cada build, o workflow registra o SHA do Eden usado e publica APK/AAB como artefatos. Releases são criadas somente a partir de builds bem-sucedidos na branch main.

## Perfil de hardware

Consulte [M23-PERFORMANCE-PROFILE.md](M23-PERFORMANCE-PROFILE.md) para o dispositivo de referência e os limites conhecidos. Não há promessa de 60 FPS: a taxa depende do jogo e da carga real no aparelho.

## Código upstream e licença

- [Eden Emulator](https://git.eden-emu.dev/eden-emu/eden)
- [Licença e avisos do Eden](https://git.eden-emu.dev/eden-emu/eden/src/branch/master/LICENSE.txt)

Este projeto mantém alterações próprias sobre o upstream. Consulte os arquivos de licença e avisos incluídos no código-fonte antes de redistribuir builds.
