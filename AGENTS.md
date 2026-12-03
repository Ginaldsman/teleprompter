# AGENTS.md — Teleprompter

Guia para agentes de IA (e pessoas) que forem modificar este projeto.

## O que é

Aplicativo web de teleprompter para celular: o texto rola sozinho, sobreposto (ou não) à
prévia da câmera frontal, e o vídeo pode ser gravado sem o roteiro aparecer no arquivo.

## Regras do projeto (não negociáveis)

- **Site estático**: HTML + CSS + JavaScript puro. Sem framework, sem bundler, sem npm,
  sem bibliotecas externas, sem CDN, sem backend e sem etapa de build.
- **Privacidade**: nada é enviado a servidor. Texto e preferências ficam no
  `localStorage` do aparelho e o vídeo é gerado no próprio navegador.
- **Idioma**: interface, mensagens, comentários e documentação em **português (pt-BR)**.
  Código (identificadores, classes, ids) em inglês/camelCase.
- **Commits**: mensagens sem acento (ex.: `Corrige sincronizacao da gravacao`), no
  imperativo, descrevendo o efeito da mudança.

## Arquivos

| Arquivo | Papel |
| --- | --- |
| `index.html` | Estrutura das telas de edição e apresentação, controles e toasts |
| `styles.css` | Layout mobile-first, temas claro/escuro, camada de câmera, selo REC |
| `app.js` | Toda a lógica: persistência, medição, rolagem, câmera, gravação, Wake Lock |
| `README.md` | Documentação do usuário final |
| `AGENTS.md` | Este guia |

Não há `package.json`, testes automatizados nem arquivos gerados. O que está no repositório
é exatamente o que é publicado.

## Arquitetura do `app.js`

- Uma única IIFE com `'use strict'`. Nada de módulos ES; os arquivos são servidos direto.
- `DEFAULTS`, `LIMITS` e `prefs` (persistidas em `localStorage` sob
  `teleprompter.prefs.v1`). **Não troque a chave sem migração.**
- `state` concentra o estado de execução (modo, rolagem, câmera, gravação).
- Fluxo principal: `init()` → `bindEvents()` → `measure()` → `frame()` (rolagem por
  `requestAnimationFrame` com delta time, independente da taxa da tela).
- Modo apresentação: `startPresentation()` / `exitPresentation()` alternam as telas e
  as classes `is-presenting` no `<html>` e no `<body>`.
- Câmera: `getUserMedia({ video, audio })` numa **única chamada** (mesmo relógio de
  captura para as duas tracks), prévia espelhada por CSS.
- Gravação: canvas 1280×720 redesenhado a cada quadro da tela e gravado por
  `canvas.captureStream(30)` (vídeo CFR), combinado com o áudio do mesmo stream,
  via `MediaRecorder` (MP4, com fallback para WebM). O texto nunca entra no arquivo.
- Wake Lock: mantido enquanto o texto rola **ou** há gravação; liberado ao sair.
- Página oculta: a gravação é encerrada, o download fica pendente e é feito ao voltar.

## Versionamento (obrigatório)

A versão aparece no cabeçalho da tela principal, ao lado do título.

- **Fonte da verdade**: constante `APP_VERSION` no topo do `app.js`.
- **Fallback**: o `<span id="appVersion">` no `index.html` deve conter o mesmo número
  (para o caso de o JS não carregar).
- **Semver**: correção → `patch`; recurso novo → `minor`; mudança incompatível → `major`.
- **Toda modificação publicada incrementa a versão** nos dois lugares. Se a mudança for
  visível ao usuário, registre também no `README.md`.

## Testes

Não existe suíte automatizada. Antes de publicar:

1. `node --check app.js` (sintaxe).
2. Abrir o app por HTTP (não `file://`) e testar: editor, apresentação, rolagem,
   pausa/retomada, tema, espelhamento, contagem regressiva.
3. Modo câmera (precisa de HTTPS ou `localhost`): ligar/desligar, gravar, parar,
   sair da apresentação durante a gravação e conferir o arquivo baixado.
4. Layouts estreitos: 320 px, 390 px e 568×320 (paisagem).

Para inspecionar um vídeo gerado, existe um script auxiliar **fora do repositório** que lê
MP4 fragmentado e mostra duração real por track, taxa de quadros, offset A/V e buracos de
timestamp:

```
python C:\Users\ginal\AppData\Local\Temp\opencode\analyze_mp4.py "<arquivo.mp4>"
```

## Publicação

- O deploy é estático na **Vercel**, a partir do branch `main`.
- Publicar = `git push origin main`. Não há variáveis de ambiente nem passo de build.
- Se a mudança não aparecer no celular, confira a versão no cabeçalho e recarregue sem
  cache (o número da versão existe justamente para isso).

## Armadilhas conhecidas

- **Câmera só em contexto seguro**: HTTPS ou `localhost`. Em HTTP pela rede local a
  câmera fica indisponível (o resto do app continua funcionando).
- **MP4 do Android é fragmentado (fMP4)**: `mvhd`/`mdhd` podem vir com duração 0 e a
  real fica nos `moof`. Ferramentas simples leem errado.
- **VFR causa dessincronia**: gravar a track da câmera direto gera quadros com duração
  irregular; players que ignoram timestamps (galeria, WhatsApp, editores) "esticam" o
  vídeo e o áudio desencontra. Por isso a gravação passa por canvas a 30 fps fixos.
- **Microfone**: fica aberto junto com a câmera (mesmo stream) e é desabilitado fora da
  gravação. Evite pedir `getUserMedia` de áudio em chamada separada — reintroduz offset.
- **Wake Lock**: sem ele a tela bloqueia e o Android suspende a câmera no meio da
  gravação. Não libere o lock enquanto `state.recording` for verdadeiro.
- **iOS/Safari**: tela cheia de elemento é limitada e o download pode abrir a folha de
  compartilhamento em vez de salvar direto. `canvas.captureStream` pode faltar; nesse
  caso o código cai para a track original da câmera.
- **Texto do usuário**: sempre via `textContent`; nunca `innerHTML`.
