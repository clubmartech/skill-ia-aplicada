# Interface — ia-aplicada

**Quando entra:** IA aplicada à operação: escolher abordagem (prompt, prompt + acervo, RAG, fine-tuning, agente ou nada de IA), avaliar saída com casos reais e critério binário, guardrails de marca e de dado, disclosure, e custo por token traduzido em custo por unidade de trabalho. Use para "vale automatizar com IA", "RAG ou prompt", "avaliar a saída da IA", "alucinou", "quanto custa por artigo ou imagem", "guardrail", "disclosure". NÃO use para modelo, preço ou parâmetro de API (`claude-api`), implementar RAG, eval, guardrail ou cache em código (skills `llm-*`), gerar imagem (`imagens-de-destaque`), GEO (`seo-e-geo`) nem o texto publicado (`redacao-editorial`).

**Recebe:** tarefa, dados, risco, custo e critério de avaliação

**Entrega:** abordagem de IA com avaliação, limites e operação definida

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Formatos e documentos** — `../roteador-de-skills/references/interfaces/formatos.md`. Ao escolher o artefato, o canal e o executor de documento ou peça.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se uma afirmação importante ainda não estiver sustentada → exigencia-de-evidencia** (`propria:exigencia-de-evidencia`). Entregue: abordagem de IA com avaliação, limites e operação definida; decisões, fontes, restrições e pendências preservadas. Localização: `../exigencia-de-evidencia/SKILL.md`.
- **Se o processo precisar ser conectado a sistemas → automacoes-integracoes** (`propria:automacoes-integracoes`). Entregue: abordagem de IA com avaliação, limites e operação definida; decisões, fontes, restrições e pendências preservadas. Localização: `../automacoes-integracoes/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir comportamento real, compatibilidade, referências e efeitos externos; não declarar execução pela existência de instrução.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
