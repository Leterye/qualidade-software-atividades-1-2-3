# Atividade 2 Papéis e responsabilidades na qualidade

**Integrante:** Leterye Frolich  
**Sistema:** LocalEats

A qualidade do fluxo de acesso depende de requisitos claros, implementação correta e verificação do comportamento esperado. A proposta abaixo distribui essas atividades entre papéis de uma equipe de desenvolvimento. Os papéis representam funções organizacionais; a autoria desta análise é individual.

## Tarefa 1 Diagnóstico da situação

Os problemas abaixo são situações de organização consideradas para esta proposta, sem constituir uma auditoria da equipe real do LocalEats.

| Problema considerado | Consequência | Ação proposta |
| --- | --- | --- |
| Declarar o login concluído apenas porque a tela foi implementada. | O fluxo pode ser entregue sem validar entrada correta, dados ausentes e credenciais inválidas. | Definir critérios de aceitação e condições de conclusão antes da implementação. |
| Concentrar a responsabilidade pela qualidade no QA. | Defeitos de requisitos e de código chegam mais tarde à validação. | Incluir revisão de requisitos, testes unitários e revisão de código nas responsabilidades da equipe. |
| Comunicar defeitos apenas verbalmente. | A equipe pode perder os passos de reprodução, a prioridade e o histórico da correção. | Registrar os problemas e acompanhar sua situação até o novo teste. |

A qualidade é compartilhada. O responsável pelo produto define o comportamento esperado; o desenvolvedor implementa e testa o código; o QA planeja verificações e comunica riscos; a liderança técnica orienta as decisões de implementação. A colaboração entre esses papéis reduz a dependência de uma única etapa final de testes.

## Tarefa 2 Papéis e competências

Responsabilidade é uma atividade ou resultado pelo qual um papel responde. Competência é o conhecimento, a habilidade ou a atitude necessária para realizar essa responsabilidade.

| Papel | Responsabilidades de qualidade | Competências técnicas | Competências comportamentais |
| --- | --- | --- | --- |
| Responsável pelo Produto | Esclarecer as regras de acesso, definir critérios de aceitação, priorizar correções e aprovar a entrega do ponto de vista do produto. | Análise de requisitos, critérios de aceitação e priorização de backlog. | Comunicação, negociação, organização e compreensão das necessidades dos usuários. |
| Desenvolvedor | Implementar login e cadastro, criar testes unitários, corrigir defeitos e participar da revisão de código. | Programação, depuração, Git, testes unitários e tratamento de entradas. | Atenção aos detalhes, colaboração e responsabilidade pelas entregas. |
| QA ou Analista de Qualidade | Identificar riscos, projetar testes, executar cenários, registrar defeitos e verificar correções. | Particionamento de equivalência, especificação de casos, testes de sistema e registro de evidências. | Pensamento crítico, organização e comunicação objetiva dos problemas. |
| Liderança Técnica | Definir padrões, revisar decisões de implementação e avaliar as condições técnicas para liberar uma versão. | Arquitetura, revisão de código, integração e práticas de segurança. | Liderança, escuta, tomada de decisão e colaboração. |

Esses papéis cobrem a definição do que deve funcionar, a construção da solução, sua avaliação e a coordenação técnica. Em uma equipe pequena, uma pessoa pode exercer mais de um papel, mas as responsabilidades devem continuar explícitas.

## Tarefa 3 Matriz de responsabilidades

### Matriz RACI proposta

**R:** executa a atividade. **A:** responde pela decisão ou resultado final. **C:** é consultado. **I:** é informado. Cada linha possui um único A; R/A significa que o mesmo papel executa e responde pelo resultado.

| Atividade | Produto | Desenvolvedor | QA | Liderança Técnica |
| --- | --- | --- | --- | --- |
| Definir critérios de aceitação de login e cadastro | R/A | C | C | C |
| Revisar requisitos e identificar ambiguidades | A | C | R | C |
| Implementar a funcionalidade | I | R | C | A |
| Revisar o código | I | C | I | R/A |
| Criar e manter testes unitários | I | R/A | C | C |
| Planejar os testes de sistema | C | C | R/A | C |
| Executar testes e registrar defeitos | I | C | R/A | I |
| Priorizar a correção de defeitos | R/A | C | C | C |
| Corrigir defeitos | I | R | C | A |
| Verificar as correções | I | C | R/A | I |
| Aprovar a disponibilização de uma versão | A | I | C | R |

A liderança técnica realiza a avaliação de prontidão da versão, enquanto Produto toma a decisão final de disponibilização com base nos resultados e riscos apresentados pelo QA. A aprovação não dispensa os critérios de saída do plano de testes.

### Lacuna e solução

Uma lacuna possível é terminar os testes sem definir quem decide se um defeito impede a liberação. Isso pode levar à publicação de uma versão mesmo quando o login de usuários válidos não funciona.

A matriz resolve essa lacuna ao atribuir a aprovação final a Produto, a avaliação técnica à Liderança e a comunicação das evidências ao QA. Para este fluxo, um defeito confirmado que impeça o acesso de usuários válidos ou permita acesso indevido deve bloquear a liberação até ser corrigido e verificado.

### Práticas recomendadas

**Critérios de aceitação e Definition of Done.** Produto, Desenvolvimento, QA e Liderança devem combinar o comportamento esperado antes de iniciar o trabalho. Para o login, os critérios incluem apresentar os campos corretos, aceitar credenciais válidas de uma conta de teste e negar acesso com dados inválidos. A Definition of Done deve exigir critérios atendidos, código revisado, testes executados e ausência de defeitos críticos ou altos em aberto no fluxo. Essa prática reduz entregas consideradas concluídas apenas pela aparência da tela.

**Registro e acompanhamento de defeitos.** QA registra título, ambiente, pré-condições, dados de teste, passos, resultado esperado, resultado observado, severidade e evidências. Produto define a prioridade com apoio técnico; Desenvolvimento corrige; QA repete o teste e verifica os fluxos relacionados. O registro passa por estados como aberto, em correção, aguardando verificação e encerrado. Essa prática evita perder problemas relatados em conversas.

### Exemplo de responsabilidade compartilhada

Se a opção “Criar Conta” deixar de exibir o campo de nome, QA registra o problema e sua evidência. Produto confirma que o campo faz parte do comportamento esperado. Desenvolvimento corrige a alternância dos formulários, a Liderança revisa a solução e QA repete a navegação nos dois sentidos. Cada papel contribui para resolver o mesmo defeito.

## Uso de inteligência artificial

**Ferramenta:** ChatGPT por meio do Codex. A ferramenta auxiliou na organização dos papéis, na redação e na construção da matriz. A estrutura das tarefas foi baseada nos documentos do grupo. A revisão desta proposta verificou a coerência entre responsabilidades e competências, a existência de um único aprovador por linha e a ligação entre a lacuna e a solução apresentada.
