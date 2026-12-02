# Perfil Android de referência — Skyline-Dimm

## Dispositivo de referência

- Modelo: Samsung Galaxy M23 (SM-M236B).
- Plataforma: Qualcomm Snapdragon 750G / SM7225.
- GPU: Qualcomm Adreno 619.
- ABI de compilação: arm64-v8a.
- Sistema mínimo da variante Legacy: Android 10 (API 29).

## Objetivo

Priorizar inicialização confiável, compatibilidade e estabilidade em dispositivos Android ARM64 de recursos intermediários, sem degradar a compatibilidade geral do Eden.

## Regras de desempenho

- Não forçar resolução interna, clock de GPU ou frequência de CPU por padrão.
- Não habilitar opções experimentais de backend sem suporte confirmado no build.
- Quando NCE não estiver disponível no binário, usar Dynarmic como fallback de CPU.
- Manter as configurações gráficas do usuário e evitar mudanças automáticas que possam causar tela preta.
- Validar Vulkan e drivers no aparelho real; compilação ARM64, isoladamente, não comprova compatibilidade de todos os drivers.

## Limites conhecidos

- 60 FPS não é garantido; depende do jogo, shader cache, driver, temperatura e limites térmicos.
- O workflow de CI valida compilação, pacote, assinatura e presença de bibliotecas ARM64. Não substitui testes de jogo no Galaxy M23.
- Não incluir otimizações específicas para Adreno que prejudiquem dispositivos Mali ou outros GPUs Android.

## Base de código

Este perfil acompanha o código do [Eden Emulator](https://git.eden-emu.dev/eden-emu/eden). O SHA upstream de cada compilação fica no artefato upstream-commit.txt.
