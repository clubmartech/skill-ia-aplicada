# Política de uso do fornecedor do modelo

Referência da skill `ia-aplicada`. Abra quando um fluxo de produção depender de modelo de terceiro, de agregador ou de revendedor de acesso. **Políticas mudam: leia a versão vigente na página oficial do fornecedor e registre a data.**

## Exemplo datado: política de uso da OpenAI (em vigor desde 20/11/2026)

As [Usage Policies da OpenAI](https://openai.com/policies/usage-policies/) ([o que mudou](https://help.openai.com/en/articles/12092907-were-updating-our-usage-policies)) mudam três conferências que servem de modelo para qualquer fornecedor:

- **Intermediários precisam de aprovação prévia.** Plataforma que dá a terceiros acesso direto aos modelos (agregador, "acesso a vários modelos numa assinatura") precisa de revisão e aprovação prévias do fornecedor. Integrar o modelo para alimentar função própria não basta para cair na regra. Antes de depender de um agregador num fluxo de produção, peça a ele confirmação por escrito de que tem a aprovação; acordos e permissões existentes seguem valendo, segundo o fornecedor.
- **Saída do modelo não treina alternativa ao fornecedor.** Vedado usar modelo ou saída para gerar dados de treino ou feedback de treino de modelo pensado como substituto dos serviços dele. Avaliação, benchmarking, pesquisa e desenvolvimento de software seguem permitidos. A fronteira entre avaliar e treinar é caso a caso, com o jurídico.
- **Inventário.** Cada fluxo que chama modelo do fornecedor (direto ou via terceiro) fica listado com o caminho de acesso, para saber quem é afetado quando a política mudar. Produto voltado a menor ou uso de alto risco tem regras próprias citadas no registro de mudanças, e cruza com as regras de menores da jurisdição (`governanca-e-privacidade`).

## O que fazer com qualquer fornecedor

1. Liste os fluxos que chamam modelo externo (`ia.fluxos_em_producao`) com o caminho de acesso (direto, agregador, plugin).
2. Para cada um, leia: uso permitido, proibições de treino com a saída, regras de revenda ou acesso por terceiros, retenção de dados enviados, e se o plano usado permite treino com seus dados (e como desligar).
3. Guarde data e link da versão lida; reabra quando o fornecedor anunciar mudança.
4. Dado pessoal enviado ao fornecedor é transferência e tratamento por operador: conferir contrato de tratamento e a regra de transferência internacional da sua jurisdição.
