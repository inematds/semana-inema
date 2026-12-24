# semana-inema — a semana sem sobrecarga

[![semana-inema](guia/assets/banner.jpg)](https://inematds.github.io/semana-inema/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O semana-inema é um kit gratuito para quem cuida de uma comunidade (grupo de Telegram, WhatsApp, turma, lista de e-mail). Toda semana ele lê o que saiu de novo nas suas fontes e monta uma edição curta com sete partes: a única coisa a fazer, o caminho para cada caso, as vitórias dos membros, o que chegou, o que pode ignorar, onde pedir ajuda e quem mais ajudou. Sai em três formatos: mensagem de Telegram, e-mail e página. Precisa só de Python no computador; nada é publicado sozinho.

> Sua comunidade não precisa de mais conteúdo. Precisa saber o que fazer.

## 📖 Guia de uso

Guia completo (o método + passo a passo): **https://inematds.github.io/semana-inema/guia/**

## Quanto custa

O guia e o kit são gratuitos, e o programa roda no seu computador sem cobrar por uso. A IA é opcional: se quiser ajuda para escolher a única coisa da semana, use a sua assinatura do Claude Code ou do Codex (confira o preço no site oficial). À mão, não gasta nada.

- **🧠 IA:** Opcional: lê o rascunho da semana, escolhe a única coisa a fazer e escreve a edição. Gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** Junta as novidades da semana, monta o rascunho e gera a mensagem de Telegram, o e-mail e a página. Usa só Python e não gasta IA.

## O que vem no kit

Este kit serve para transformar as novidades da semana em uma edição curta, que mostra à sua comunidade a única coisa a fazer e o que pode esperar. Para isso, você recebe:

**As peças principais**

- **[Rascunho da semana](semana.py)**: junta o que saiu nas suas fontes nos últimos 7 dias, com data e link quando houver, mais as vitórias e os ajudantes.
- **[Gerador dos três formatos](semana.py)**: monta a edição de sete partes como mensagem de Telegram, e-mail e página, e divide a mensagem se ficar longa.
- **[Pedido pronto para a IA](prompts/escolher-a-unica-coisa.md)**: orienta o Claude Code ou o Codex a escolher a única coisa da semana e a dizer o que pode ficar para depois.
- **[Ficha da edição](edicao.md)**: guarda a escolha da semana: a tarefa única, o caminho para cada caso e o que pode ignorar. Vem preenchida como exemplo.
- **[Ficha de vitórias](vitorias.md)**: reúne o que os membros fizeram funcionar, uma linha por pessoa, para entrar na edição.
- **[Ficha de quem ajudou](ajudantes.md)**: registra quem respondeu dúvidas no grupo; o número que você anota define a ordem do ranking.

**O que vem junto**

- **[Modelo de configuração](config.modelo.json)**: traz os campos para trocar pelo nome, link, texto de ajuda e fontes de novidades da sua comunidade.
- **[Exemplo de uma semana real](exemplos/2026-11-08)**: mostra uma edição do INEMA do começo ao fim: lista de publicados, rascunho, três formatos e imagens da tela.
- **[Configuração do exemplo](config.exemplo.json)**: permite gerar a edição de exemplo no seu computador antes de colocar os dados da sua comunidade.
- **[Testes automáticos](tests/test_semana.py)**: confere se o programa respeita as datas da semana, o limite do Telegram e as sete partes da edição.

## O processo, do início ao fim

Quem faz: 🧠 o moderador (você) · ⚙️ o script · 🤖 um agente (Claude Code ou Codex), opcional.

| # | Passo | Comando / arquivo | Quem |
|---|---|---|---|
| 1 | Ver o exemplo pronto (lê a cópia da semana do INEMA que vem no kit) | `python3 semana.py gerar --config config.exemplo.json --de 2026-11-01 --ate 2026-11-08` | ⚙️ |
| 2 | Configurar uma vez: nome, link, plantão (o texto da seção "Travou?") e a sua tabela de publicados | `cp config.modelo.json config.json`, depois `config.json` e `publicados.md` | 🧠 |
| 3 | Durante a semana, anotar vitórias e quem ajudou (com licença das pessoas) | `vitorias.md`, `ajudantes.md` | 🧠 |
| 4 | Juntar o que chegou na semana e montar o rascunho | `python3 semana.py rascunho` → `saida/<data>/rascunho.md` | ⚙️ |
| 5 | Escolher a única coisa, a tabela "seu caso → seu caminho" e o "pode ignorar" | colar `prompts/escolher-a-unica-coisa.md` → escreve `edicao.md` | 🤖 (ou 🧠 à mão) |
| 6 | Ler e ajustar a escolha (a linha `semana:` tem que ser o último dia da semana; edição de outra semana é recusada) | `edicao.md` | 🧠 |
| 7 | Gerar os três formatos | `python3 semana.py gerar` → `telegram.md` (+ `telegram-2.md`…), `email.html`, `pagina.html` | ⚙️ |
| 8 | Conferir e publicar (o kit não envia nada) | colar no grupo, no e-mail, no site | 🧠 |

Para uma semana que não termina hoje, passe as datas nos passos 4 e 7: `--ate AAAA-MM-DD` (último dia) e, se quiser, `--de AAAA-MM-DD`. Sem `--de`, a janela é de 7 dias terminando no `--ate`.

## Começar

```bash
git clone https://github.com/inematds/semana-inema.git
cd semana-inema
python3 -m unittest discover -s tests
python3 semana.py gerar --config config.exemplo.json --de 2026-11-01 --ate 2026-11-08
```

Depois, para a sua comunidade: crie o `publicados.md`, copie o modelo genérico por cima do config (`cp config.modelo.json config.json`; no Windows, `copy`), troque nele o nome, o link e o plantão, apague os exemplos de `vitorias.md`/`ajudantes.md` e rode:

```bash
python3 semana.py rascunho
python3 semana.py gerar
```

Formato do `publicados.md` (uma linha por publicação; sem "publicado" fica de fora):

```markdown
| Tema | Data | Estado |
|---|---|---|
| Aula: o primeiro agente | 05/11/2026 | publicado 05/11/2026 — https://exemplo.com/aula |
| Guia do backup | 06/11/2026 | em produção |
```

Só biblioteca padrão do Python 3 (nada de `pip install`). No Windows, troque `python3` por `py`.

## As sete seções

1. **A única coisa desta semana** — uma tarefa que termina com 1 resultado funcionando (não "assisti o vídeo").
2. **Seu caso → seu caminho** — tabela "usa X → veja Y".
3. **Vitórias da comunidade** — de `vitorias.md`: `- Nome — o que fez — link`.
4. **O que chegou** — lido das fontes, só o que caiu na janela da semana.
5. **Pode ignorar** — 2 a 4 novidades que podem esperar, com o motivo.
6. **Travou?** — onde e como pedir ajuda (texto do plantão no `config.json`).
7. **Quem mais ajudou** — ranking manual de `ajudantes.md` (opcional; vazio aparece como vazio).

## Fontes de "O que chegou" (`config.json` › `fontes`)

| tipo | O que lê | Campos |
|---|---|---|
| `tabela_md` | Tabela Markdown de publicações. Entra a linha cujo estado começa com a palavra de `so_com` (no INEMA, "publicad", que vale para publicado e publicada; em inglês, "published"); a data é a escrita depois dessa palavra (dd/mm ou dd/mm/aaaa) ou, se faltar, a da coluna de data. Linhas sem data ficam de fora e são contadas. | `caminho`, `coluna_titulo`, `coluna_data`, `coluna_estado`, `so_com`, `padrao_id_youtube` (opcional) |
| `git_log` | Commits dos repositórios listados, na janela da semana (sem merges). | `repos`, `ignorar_prefixos`, `link_repo` |
| `feed` | Arquivo salvo no disco: JSON (`titulo`/`data`/`link`) ou RSS/Atom. URL não é lida (o kit não usa rede). | `caminho` |

Cada fonte liga e desliga com `"ativo": true/false`.

## Telegram: limite de 4.096

O texto do Telegram é contado como o Telegram conta (unidades UTF-16: emoji vale 2). Se passar de 4.096, o kit divide em `telegram.md`, `telegram-2.md`… cortando de preferência no início de uma seção. O teste `tests/test_semana.py` confere que nenhuma parte passa do limite e que nada se perde.

## Exemplo real: a semana do INEMA (01 a 08/11/2026)

Em [`exemplos/2026-11-08/`](exemplos/2026-11-08/): `publicados.md` (cópia limpa da semana), `rascunho.md`, `telegram.md`, `email.html`, `pagina.html` e prints em 1440 px e 390 px. O kit vem configurado para o INEMA (lê a tabela de produções de vídeo do INEMA); troque o `config.json` para a sua comunidade.

- Tabela lida (08/11/2026): 90 linhas, 50 publicadas com data, **26 na semana**.
- A única coisa: *Responda as 6 perguntas da Escada do Negócio com IA e escolha UM negócio para começar.*
- Telegram: 3.671 caracteres, 1 mensagem.
- Vitórias do exemplo: entregas do próprio INEMA, marcadas "(exemplo)". Ajudantes: vazio (o kit não inventa nomes).

Comandos usados:

```bash
python3 semana.py rascunho --de 2026-11-01 --ate 2026-11-08 --saida exemplos
python3 semana.py gerar    --de 2026-11-01 --ate 2026-11-08 --saida exemplos
```

## Arquivos

| Arquivo | Para quê |
|---|---|
| `semana.py` | o script (rascunho e gerar) |
| `config.json` | comunidade, link, plantão, fontes (vem com o INEMA, que lê a tabela interna de produções) |
| `config.exemplo.json` | roda o exemplo em qualquer clone (lê `exemplos/2026-11-08/publicados.md`) |
| `config.modelo.json` | modelo genérico para a sua comunidade (lê `publicados.md`); copie por cima do `config.json` |
| `vitorias.md`, `ajudantes.md` | o que o moderador anota na semana |
| `edicao.md` | a escolha da semana (única coisa, seu caso, pode ignorar); a que vem no kit é o exemplo do INEMA |
| `prompts/escolher-a-unica-coisa.md` | pedido pronto para o Claude Code ou o Codex |
| `tests/` | testes sem rede (`python3 -m unittest discover -s tests`) |
| `exemplos/` | a edição real do INEMA |
| `guia/` | página de apresentação e guia (PT/EN/ES) |

## Licença

MIT. Feito pelo [INEMA.CLUB](https://inema.club).
