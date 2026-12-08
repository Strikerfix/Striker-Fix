# Striker Fix

Jogo mobile em HTML/JavaScript, com empacotamento Android via Capacitor.

## Jogar
Depois que o workflow **Publicar jogo (atualização automática)** concluir, abra:
https://strikerfix.github.io/Striker-Fix/

O jogo usa `game.html` como arquivo principal e deve ser testado em celular na orientação horizontal.

## APK Android
O workflow **Build Striker Fix APK** compila um APK de depuração e publica o arquivo como artefato do GitHub Actions:
1. Abra a aba **Actions** deste repositório.
2. Selecione a execução **Build Striker Fix APK**.
3. Aguarde o status ficar verde.
4. Abra a execução e baixe o artefato **Striker-Fix-APK**.
5. Extraia o ZIP do artefato e instale `app-debug.apk` no Android.

## Estrutura
- `game.html`: jogo.
- `index.html`: carregador do jogo.
- `version.json`: versão publicada.
- `.github/workflows/pages.yml`: publicação web.
- `.github/workflows/build-apk.yml`: compilação Android.

Observação: a primeira compilação e a publicação precisam terminar com sucesso no GitHub Actions. Este repositório não contém um APK até o workflow produzir o artefato.
