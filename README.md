# MyFitGoalApp

App pessoal para acompanhar treinos, hidratação e medições corporais. Funciona offline, não tem login e não conta calorias.

## Funcionalidades

- **Início:** saudação, resumo da semana (ginásio, corrida, próximo evento), água de hoje e atividade dos últimos 7 dias.
- **Calendário:** idas ao ginásio, corridas e eventos assinalados por dia, com a água bebida face à meta.
- **Ginásio:** hora de entrada e de saída com a duração calculada, e exercícios com séries, repetições e carga.
- **Corrida/Passadeira:** duração e distância, com ritmo e velocidade calculados.
- **Evolução:** tempo de treino, carga máx./volume/1RM estimado por exercício, evolução da corrida e da hidratação.
- **Corpo:** peso, IMC, gordura corporal, gordura subcutânea, gordura visceral, água corporal, massa muscular e massa óssea.

## Como usar

Abre o `index.html` num navegador. É um ficheiro único, sem dependências.

Os dados ficam no `localStorage` do navegador. Em **Definições → Exportar cópia** podes fazer uma cópia de segurança ou passar os dados para outro dispositivo.

## Instalar no telemóvel

A app é uma PWA (manifest + service worker): instala-se a partir do GitHub Pages e depois funciona sem internet.

1. Ativa o GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.
2. No telemóvel, abre `https://cssra1-iscte.github.io/MyFitGoalApp/`.
   - **Android (Chrome):** menu ⋮ → *Instalar app* (ou Definições da app → *Instalar app no dispositivo*).
   - **iPhone (Safari):** botão Partilhar → *Adicionar ao ecrã principal*.

Ao publicar uma nova versão, aumenta `VERSION` em `sw.js`.
