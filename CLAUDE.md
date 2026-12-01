# futsalcma — gerenciador da pelada

> Memória do projeto para o Claude Code. Montado em 2026-12-01 a partir das
> conversas anteriores + conferência no código. Se algo aqui divergir do
> código, o código vence — e atualize este arquivo.

## O que é

App de uma página para organizar a pelada: sorteio de times, fila, placar e
cronômetro, pagamentos (Pix), cobrança, relatório e histórico. Usado no
celular por vários organizadores ao mesmo tempo (estado sincronizado).

- **Código:** tudo em `index.html` (HTML + CSS + JS inline, ~2.400 linhas).
  Também `sw.js` + `manifest.webmanifest` + ícones (PWA instalável),
  `qrcode.jpeg` (QR do Pix).
- **Repo:** GitHub `akx5022/futsalcma`. Clone local fixo:
  `C:\Users\gabri\Downloads\futsalcma`. (A pasta `Downloads\futsalcma-corrigido`
  é cópia velha de jul/2026 — não usar.)
- **Deploy:** Vercel ligada ao GitHub — `git push` na `main` publica em
  `https://futsalcma.vercel.app`. Projeto Vercel no scope **futsalcma**.
- **Contas:** a conta dos apps (GitHub/Vercel) é a `akx5022`; a credencial git
  salva no PC é do `gabrielgiacco`, que é colaborador do repo — push funciona.

## Nuvem (Supabase)

- Projeto `futsalcma`, id `szzutoiqvidchukkdaxu` (org MAGNA LOG CODE, região
  sa-east-1, plano free — **pausa após ~1 semana sem uso**; se o app parar de
  sincronizar, verificar se o projeto foi pausado).
- `public.pelada`: linha única `id=1`, coluna `estado jsonb` com todo o estado
  compartilhado. RLS: anon com select/update/insert só na linha 1. Realtime
  ligado (sincroniza os aparelhos ao vivo).
- `public.pelada_historico`: `data` (default hoje, America/Sao_Paulo) +
  `resumo jsonb`. RLS anon select/insert/update. `novaPelada()` arquiva a
  pelada atual aqui (`arquivarPelada()`) antes de zerar.
- Cliente: `@supabase/supabase-js@2` via CDN + chave publishable no HTML.
  Fallback em `localStorage` sem internet. `?offline` na URL usa outra chave
  local e não toca na nuvem (bom para testar).

## Funcionalidades (nomes no código)

- **Sorteio equilibrado por níveis:** `estrelas` (NOME→1..5, padrão 3),
  `montarTimesEquilibrados`. Tela de Níveis é **secreta**: modal
  `#niveisModal`, aberto com 5 toques no subtítulo (`tentarAbrirNiveis`).
- **Jogadores:** aba própria (cadastrar/editar/remover, lista na nuvem); nomes
  desconhecidos do grupo caem na janela "Quem é?". Mensalistas configuráveis
  (`mensalistas`).
- **Partida:** modos `modoJogo` = `'7e2'` (7 min ou 2 gols) ou 10 min — 2 gols
  encerram nos dois. Gol é marcado **no jogador** (`golsJogadores`), soma no
  placar do time e na artilharia. Empate zera `partidasSeguidas` dos dois.
- **Cronômetro sincronizado:** horário-alvo `timerFim` no estado compartilhado,
  calculado pela **hora do servidor** (corrige relógio diferente entre
  aparelhos); tique local, sirene 1x por partida.
- **Comemoração em tela cheia** (gol/vitória/empate), sincronizada via
  `ultimoEvento`; gol na cor do time que marcou.
- **Cores dos times** escolhidas pelo admin (`coresTimes`, `corDoTime`).
- **Desfazer:** botão/Ctrl+Z, pilha local `pilhaDesfazer` de snapshots.
- **Relatório:** artilharia da pelada (zera a cada pelada, envia no WhatsApp),
  ranking de artilharia do mês e artilheiro de cada pelada (busca o mês no
  `pelada_historico`).
- **Cobrança:** pelada atual + última; marcar pago/pendente; cobrar no WhatsApp.
- **Histórico:** 2 últimas peladas (vitorioso + artilheiro); aviso para não
  duplicar pelada no mesmo dia.

## Testes

- `node --test tests/*.test.js` (no Windows, `node --test tests/` **não**
  funciona — resolve como módulo). Harness `tests/harness.js` roda o script
  inline do `index.html` num `vm` com DOM falso.
- Estado em 2026-12-01: **59 de 60 passam.** Falha
  `tests/menu.test.js:31` — "a artilharia zera numa nova pelada (novo
  sorteio)": `golsJogadores` continua `{ ANA: 3 }` após o sorteio. Verificar se
  é bug ou se o teste ficou para trás depois de "artilharia zera a cada
  pelada" (zerar em `novaPelada` em vez de no sorteio).

## Como trabalhar aqui

- Não testar (nem navegador, nem `node --test`) antes do push: o dono pediu para
  fazer só a alteração, commitar e dar push direto (push na `main` publica na hora).
- Spec e plano do redesign: `docs/superpowers/specs/` e `docs/superpowers/plans/`.
- Pendência antiga, se pedirem: senha só para o organizador editar (hoje
  qualquer um com o link edita).
