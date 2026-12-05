# ia-aplicada

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Camada de IA**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

IA aplicada à operação: escolher abordagem (prompt, prompt + acervo, RAG, fine-tuning, agente ou nada de IA), avaliar saída com casos reais e critério binário, guardrails de marca e de dado, disclosure, e custo por token traduzido em custo por unidade de trabalho.

**Quando usar.** Use para "vale automatizar com IA", "RAG ou prompt", "avaliar a saída da IA", "alucinou", "quanto custa por artigo ou imagem", "guardrail", "disclosure".

**Quando não usar.** NÃO use para modelo, preço ou parâmetro de API (`claude-api`), implementar RAG, eval, guardrail ou cache em código (skills `llm-*`), gerar imagem (`imagens-de-destaque`), GEO (`seo-e-geo`) nem o texto publicado (`redacao-editorial`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Descreva o problema de negócio e quem usará o resultado, não a tecnologia que imagina.
2. Peça a escolha de abordagem (prompt, prompt com acervo, busca em base, ajuste fino, agente) com critério.
3. Exija o plano de avaliação do que a IA produzir e a estimativa de custo antes de implantar.

## Exemplo

**Pedido ao agente:**

> Quero que uma IA responda dúvidas de clientes sobre prazos e trocas na minha loja online em Joanesburgo, com o texto da política que já tenho.

**O que você recebe:**

Recomendação: prompt com a política no contexto (base pequena e estável), sem busca em base nem ajuste fino. Conjunto de 20 perguntas de teste com resposta esperada, critério de aprovação, regra de escalar para humano quando a política não cobrir, limites de dado do cliente e estimativa de custo por mil conversas com a premissa explícita.

## O que vem no repositório

```
SKILL.md
references/
  catalogo-prompts.md
  contexto-do-projeto.md
  interface.md
  piloto-adocao-ia.md
  politicas-de-fornecedores-de-modelo.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.tom_de_voz` | ex.: direto e próximo; técnico e sóbrio; divertido |
| `marca.palavras_evitar` | termos que a marca não usa |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `mercado.moeda` | ex.: BRL, EUR, MXN, USD |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `operacao.automacao` | ex.: n8n, Make, Zapier |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `ia.fluxos_em_producao` | ver `references/contexto-do-projeto.md` da skill |
| `ia.acervo_de_prompts` | ver `references/contexto-do-projeto.md` da skill |
| `ia.politica_de_disclosure` | ver `references/contexto-do-projeto.md` da skill |
| `ia.orcamento_de_api` | ver `references/contexto-do-projeto.md` da skill |
| `ia.relatorios_de_referencia` | ver `references/contexto-do-projeto.md` da skill |
| `ia.material_de_direcao_criativa` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-ia-aplicada
cd skill-ia-aplicada
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `ia-aplicada` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`imagens-de-destaque`](https://github.com/clubmartech/skill-imagens-de-destaque)
- [`marketing-conversacional`](https://github.com/clubmartech/skill-marketing-conversacional)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`seo-e-geo`](https://github.com/clubmartech/skill-seo-e-geo)
- [`skills-e-agentes`](https://github.com/clubmartech/skill-skills-e-agentes)
- [`stack-martech`](https://github.com/clubmartech/skill-stack-martech)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
