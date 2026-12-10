# Histórico de Prompts — EduGestão (Squad 56)

Este diretório reúne o registro de evolução dos prompts utilizados como apoio ao desenvolvimento do EduGestão durante a Residência em Software & IA (RISEUP / GrowUP 2026.1).

> **Nota de transparência:** este histórico documenta o uso de ferramentas de IA pela equipe no processo de desenvolvimento, prototipação, organização do backlog e redação técnica. Ele não representa integração de IA ao produto. O MVP não possui chamada ativa a API de LLM nem serviço de IA funcional dentro da aplicação.

## Visão geral

| ID | Objetivo | Evolução registrada | Situação |
|---|---|---|---|
| P01 | Estruturação do backlog no Taiga | v1: tarefas genéricas organizadas por fase do desafio. v2: reorganização por domínios de negócio (Cursos, Matrizes, Turmas etc.). v3: decomposição em tarefas menores e rastreáveis, buscando uma tela ou regra por tarefa. | Consolidado |
| P02 | Prompt-base de estilo visual para Figma | v1: descrições visuais abertas. v2: definição de tokens e critérios objetivos, incluindo cor #0D6E6E, fundo branco, borda de 8 px, botões com pelo menos 44 px, rótulos acima dos campos e viewport de referência 375 × 812. | Consolidado |
| P03 | Geração das telas principais no Figma | v1: a geração substituiu indevidamente campos, como “Modalidade” por “Status”. v2: inclusão de checklist explícito dos campos obrigatórios de cada tela, com rótulos e tipos esperados. | Consolidado |
| P04 | Variações de estado das interfaces | v1: concentrava-se no estado normal da tela. v2: separação das instruções para estados vazio, carregando e erro, além de situações de indisponibilidade de recursos externos quando aplicável ao protótipo. | Consolidado |
| P05 | Especificação de tarefas para o Squad | v1: instruções extensas e complexas para integrantes iniciantes. v2: formato mais direto, descrevendo separadamente o que cada tela precisa conter e fazer. | Consolidado |
| P06 | Redação e revisão documental | v1: gerou afirmação incorreta de que uma validação manual já havia sido concluída. v2: correção para apresentar a validação como plano, sem afirmar execução. v3: alinhamento da descrição tecnológica para aplicação web em React JS + Vite, em vez de aplicativo mobile nativo. | Consolidado |

## Detalhamento das iterações

### P01 — Estruturação do backlog no Taiga

- **v1 — Primeira organização:** solicitava a organização das atividades do desafio em tarefas, mas o resultado ficou genérico e agrupado por fases.
- **v2 — Organização por domínio:** o contexto foi ajustado para separar as atividades pelas áreas funcionais do sistema, como Cursos, Matrizes, Turmas e demais módulos acadêmicos.
- **v3 — Decomposição:** as tarefas foram divididas em unidades menores, com foco em uma tela ou regra por tarefa, facilitando a distribuição e o acompanhamento pelo Squad.

**Aprendizado:** fornecer o domínio de negócio e pedir tarefas menores torna o backlog mais claro e executável.

### P02 — Prompt-base de estilo visual para Figma

- **v1 — Referência aberta:** descrevia o estilo visual de forma ampla, deixando decisões importantes sujeitas à interpretação da ferramenta.
- **v2 — Restrições visuais:** passou a especificar tokens e critérios objetivos: cor de referência #0D6E6E, fundo branco, bordas de 8 px, botões com área mínima de 44 px, rótulos acima dos campos e viewport mobile de referência 375 × 812.

**Aprendizado:** critérios visuais mensuráveis reduzem diferenças entre telas e facilitam a revisão dos protótipos.

### P03 — Geração das telas principais no Figma

- **v1 — Primeira geração:** em uma das telas, o campo “Modalidade” foi substituído por “Status”, alterando um requisito funcional.
- **v2 — Checklist de campos:** o prompt passou a listar os campos obrigatórios de cada tela, seus rótulos e tipos, além de orientar a ferramenta a não substituir nem acrescentar campos sem solicitação.

**Aprendizado:** a revisão do protótipo deve comparar os campos gerados com os requisitos e critérios de aceite.

### P04 — Variações de estado das interfaces

- **v1 — Estado padrão:** as instruções priorizavam a apresentação normal das telas e não detalhavam suficientemente os demais estados.
- **v2 — Estados separados:** as instruções foram divididas para contemplar interfaces vazias, carregamento e erro. Situações de indisponibilidade foram consideradas como orientação de prototipação, não como prova de integração de IA no produto.

**Aprendizado:** projetar estados alternativos evita que a documentação e os protótipos considerem apenas o cenário ideal.

### P05 — Especificação de tarefas para o Squad

- **v1 — Instruções extensas:** o detalhamento inicial ficou complexo para execução por integrantes com diferentes níveis de experiência.
- **v2 — Linguagem direta:** as tarefas passaram a usar uma estrutura objetiva, indicando o que a tela precisa ter e o que precisa fazer.

**Aprendizado:** instruções curtas, específicas e verificáveis facilitam a divisão do trabalho e a validação das entregas.

### P06 — Redação e revisão documental

- **v1 — Afirmação não comprovada:** uma versão do texto afirmou que a validação manual já havia sido concluída, embora isso não estivesse confirmado.
- **v2 — Correção do status:** a redação foi ajustada para apresentar a validação como atividade planejada, sem declarar sua execução.
- **v3 — Alinhamento tecnológico:** a descrição foi corrigida para representar o projeto como aplicação web em React JS + Vite, JavaScript/JSX, Context API e CSS próprio, e não como aplicativo mobile nativo.

**Aprendizado:** toda afirmação técnica e de qualidade deve ser confrontada com o código, os registros do projeto e as atividades efetivamente realizadas.

## Critérios de uso e validação

Durante o trabalho, os resultados das ferramentas foram tratados como sugestões e passaram por revisão da equipe. Entre os cuidados adotados estavam:

1. Conferir os campos das telas em relação aos requisitos e critérios de aceite.
2. Verificar se as tarefas geradas correspondiam aos módulos reais do EduGestão.
3. Corrigir afirmações documentais que não possuíam comprovação.
4. Manter a descrição da stack alinhada ao código-fonte do projeto.
5. Não considerar uma proposta de IA, um prompt ou um protótipo como funcionalidade implementada no MVP.

## Limitação do registro

Este arquivo consolida o histórico P01 a P06 conforme as iterações documentadas pela equipe. Ele não atribui autoria individual nem datas específicas às versões, pois esses dados não foram informados neste registro. Para auditoria detalhada de cada alteração, devem ser consultados os commits e o histórico do Git quando disponíveis.

---

**Projeto:** EduGestão — Sistema Acadêmico e Diário Eletrônico  
**Equipe:** Squad 56  
**Repositório:** https://github.com/brunojett/EduGestaoPublica-squad-56
