# Atividade 3 Estratégia e projeto de testes

**Integrante:** Leterye Frolich  
**Sistema:** LocalEats  
**Escopo:** login e alternância entre os formulários de acesso e cadastro.

Este plano define riscos, classes de entrada e casos de teste para avaliar o fluxo de acesso. Os casos estão especificados para execução posterior. A exploração da Atividade 1 fornece evidências da interface, mas não substitui a execução completa deste plano.

## Tarefa 1 Planejamento dos testes

### Objetivo e escopo

Verificar se a interface permite escolher entre login e cadastro e se a autenticação concede acesso apenas quando as credenciais de uma conta de teste são válidas.

**Incluído:** alternância entre formulários, identificação e preenchimento dos campos de login, campos obrigatórios, formato do e-mail e aceitação ou rejeição das credenciais.

**Fora do escopo:** concluir novos cadastros, recuperação de senha, pesquisa de restaurantes, favoritos, pedidos, testes de carga e auditoria completa de segurança. Esses fluxos exigem outros dados, regras e ambientes de teste.

### Abordagem

- **Nível:** sistema, pois a avaliação ocorre pela interface e pelo resultado do fluxo de acesso.
- **Tipo:** funcional, verificando campos, navegação, validações e resultado da autenticação. Os casos de rejeição também abordam um risco de acesso indevido, sem caracterizar uma auditoria de segurança.
- **Perspectiva:** caixa-preta, utilizando entradas e saídas observáveis.
- **Técnica:** particionamento de equivalência, separando dados válidos, ausentes, com formato inválido e credenciais incorretas.

### Ambiente e responsabilidades

Utilizar navegador atualizado, conexão à internet e o [LocalEats](https://local-eats-unisenac.vercel.app/). Os testes de autenticação precisam de uma conta de teste ativa e autorizada, cuja senha fique fora do repositório. Cada caso deve iniciar sem uma sessão anterior para evitar resultados influenciados por autenticação já existente.

**Planejamento e especificação:** Leterye Frolich, com apoio de IA.  
**Execução futura e revisão dos resultados:** Leterye Frolich.  
**Dados ilustrativos:** `teste@example.com` e `email-invalido`; o primeiro é apenas um exemplo de formato e não representa uma conta cadastrada.

### Critérios

| Critério | Condição |
| --- | --- |
| Entrada | Site disponível; formulários acessíveis; regras esperadas definidas; conta de teste autorizada disponível para CT02 e CT03. |
| Saída | Todos os casos executados, resultados e evidências registrados, nenhum defeito crítico ou alto em aberto no fluxo de acesso e correções verificadas. |
| Suspensão | Aplicação indisponível, falha no ambiente ou conta de teste bloqueada, impedindo uma avaliação confiável. |
| Retomada | Ambiente ou conta restabelecidos e pré-condições novamente verificadas. |

## Tarefa 2 Riscos e técnicas de teste

### Análise dos riscos

A prioridade utiliza probabilidade e impacto em escala de 1 a 3. O produto dos valores define: 1 a 2, baixa; 3 a 4, média; 6 a 9, alta. As probabilidades são estimativas de planejamento, não frequências medidas.

| ID | Risco | Consequência | Probabilidade | Impacto | Pontuação | Prioridade |
| --- | --- | --- | --- | --- | --- | --- |
| R01 | Credenciais inválidas concederem acesso. | Acesso indevido a uma conta. | 2 | 3 | 6 | Alta |
| R02 | Credenciais válidas serem rejeitadas. | Usuário cadastrado impedido de utilizar sua conta. | 2 | 3 | 6 | Alta |
| R03 | Campos ausentes ou e-mail malformado não receberem tratamento adequado. | Tentativa inválida seguir sem orientação clara ou produzir erro inesperado. | 2 | 2 | 4 | Média |
| R04 | A alternância entre login e cadastro exibir campos incorretos. | Usuário sem acesso ao formulário necessário. | 1 | 2 | 2 | Baixa |

R01 e R02 têm prioridade alta por afetarem a proteção ou a disponibilidade das contas. R04 recebeu probabilidade menor porque a alternância funcionou na exploração pontual; essa observação não garante que funcione em todos os ambientes.

### Aplicação do particionamento de equivalência

Cada classe representa entradas ou condições com um resultado esperado semelhante. Para isolar causas, os casos de campos ausentes alteram um campo por vez.

| Classe | Condição | Representante | Resultado esperado | Casos |
| --- | --- | --- | --- | --- |
| CE01 | Conta ativa e senha correta | Credenciais da conta de teste autorizada | Acesso concedido | CT02 |
| CE02 | Conta ativa e senha incorreta | E-mail da conta de teste e senha de teste diferente da correta | Acesso negado | CT03 |
| CE03 | E-mail ausente | Campo vazio, com senha preenchida | Validação do campo e ausência de autenticação | CT04 |
| CE04 | Senha ausente | E-mail válido preenchido, senha vazia | Validação do campo e ausência de autenticação | CT05 |
| CE05 | Formato de e-mail inválido | `email-invalido`, com senha preenchida | Indicação de formato inválido e ausência de autenticação | CT06 |

CT01 complementa a técnica verificando a navegação entre os formulários. O caso de e-mail inexistente pode ser acrescentado após combinar uma massa de dados garantidamente não cadastrada; não se deve usar um endereço de outra pessoa.

## Tarefa 3 Casos de teste e rastreabilidade

Todos os casos têm **Leterye Frolich** como responsável e **Não executado** como status. As credenciais reais de teste devem ser fornecidas somente no ambiente de execução.

### CT01 Alternância entre login e cadastro

**Risco:** R04. **Técnica:** cenário funcional de navegação.

**Pré-condição:** página de login acessível, sem sessão autenticada.

1. Abrir o LocalEats.
2. Selecionar “Criar Conta”.
3. Verificar os campos de nome completo, e-mail e senha e a ação “Registrar”.
4. Selecionar a opção “Entrar” de alternância.
5. Verificar os campos de e-mail e senha e o botão de envio “Entrar”.

**Resultado esperado:** cada opção apresenta seu formulário; o campo de nome e a ação de registro não permanecem no formulário de login.

### CT02 Login com credenciais válidas

**Risco:** R02. **Técnica:** particionamento de equivalência, CE01.

**Pré-condições:** conta de teste ativa e autorizada; sessão anterior encerrada.

1. Abrir o formulário de login.
2. Informar o e-mail e a senha corretos da conta de teste.
3. Acionar o botão de envio “Entrar”.
4. Verificar o acesso à área autenticada e a identificação da conta de teste.
5. Encerrar a sessão após registrar o resultado.

**Resultado esperado:** autenticação concluída e acesso à área da conta correta.

### CT03 Login com senha incorreta

**Risco:** R01. **Técnica:** particionamento de equivalência, CE02.

**Pré-condições:** conta de teste ativa, sem bloqueio e sem sessão iniciada. Executar uma tentativa, respeitando eventuais regras de bloqueio do ambiente.

1. Abrir o formulário de login.
2. Informar o e-mail da conta de teste e uma senha diferente da correta.
3. Acionar o botão de envio “Entrar”.
4. Observar a mensagem e verificar se o usuário permaneceu sem acesso autenticado.

**Resultado esperado:** acesso negado, com indicação compreensível de falha e sem exposição de senha ou detalhes internos.

### CT04 Login sem e-mail

**Risco:** R03. **Técnica:** particionamento de equivalência, CE03.

**Pré-condição:** formulário de login aberto, sem sessão autenticada.

1. Manter o e-mail vazio.
2. Preencher somente a senha com um valor fictício de teste.
3. Acionar o botão de envio “Entrar”.
4. Observar a validação.

**Resultado esperado:** indicação de que o e-mail precisa ser preenchido, sem autenticação. A validação pode ser apresentada pelo navegador ou pela aplicação.

### CT05 Login sem senha

**Risco:** R03. **Técnica:** particionamento de equivalência, CE04.

**Pré-condição:** formulário de login aberto, sem sessão autenticada.

1. Informar `teste@example.com` no e-mail.
2. Manter a senha vazia.
3. Acionar o botão de envio “Entrar”.
4. Observar a validação.

**Resultado esperado:** indicação de que a senha precisa ser preenchida, sem autenticação.

### CT06 Login com e-mail malformado

**Risco:** R03. **Técnica:** particionamento de equivalência, CE05.

**Pré-condição:** formulário de login aberto, sem sessão autenticada.

1. Informar `email-invalido` no campo de e-mail.
2. Preencher a senha com um valor fictício de teste.
3. Acionar o botão de envio “Entrar”.
4. Observar a validação.

**Resultado esperado:** indicação do formato inválido do e-mail e ausência de autenticação.

### Matriz de rastreabilidade

| Funcionalidade | Risco | Técnica | Casos |
| --- | --- | --- | --- |
| Autenticação | R01 | Particionamento de equivalência, CE02 | CT03 |
| Autenticação | R02 | Particionamento de equivalência, CE01 | CT02 |
| Validação de campos de login | R03 | Particionamento de equivalência, CE03 a CE05 | CT04, CT05, CT06 |
| Alternância de formulários | R04 | Cenário funcional de navegação | CT01 |

### Ordem de execução e registro

Verificar primeiro CT01 para confirmar que a interface está acessível. Depois, priorizar CT02 e CT03 pelos riscos altos e executar CT04 a CT06. Se o tempo for reduzido, registrar os casos pendentes e os riscos que continuam sem cobertura.

Na execução, registrar por caso: data, ambiente, dados fictícios ou referência da conta de teste, resultado observado, status aprovado ou reprovado, evidência e identificador do defeito, quando houver. Não registrar a senha. Caso uma pré-condição não esteja disponível, usar o status bloqueado em vez de aprovado ou reprovado.

## Uso de inteligência artificial

**Ferramenta:** ChatGPT por meio do Codex. A ferramenta apoiou a criação do plano, das classes de equivalência e dos casos. A estrutura das tarefas foi baseada nos documentos do grupo. Uma escolha revisada foi usar um endereço ilustrativo como se fosse uma conta válida: CT02 passou a exigir uma conta de teste autorizada. A revisão verificou a cobertura dos quatro riscos, a coerência da prioridade e a separação entre resultados esperados e resultados efetivamente observados.
