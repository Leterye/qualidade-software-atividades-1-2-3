# Atividade 1 Fundamentos e características da qualidade

**Integrante:** Leterye Frolich  
**Sistema:** LocalEats  
**Funcionalidade analisada:** interface de acesso e alternância entre login e cadastro.

O acesso à conta depende de campos compreensíveis e de uma navegação que permita distinguir a entrada de um usuário já cadastrado da criação de uma conta. A análise relaciona essas necessidades a requisitos de qualidade e a observações da interface.

## Tarefa 1 Fundamentos da qualidade

### Necessidades explícitas e implícitas

Uma necessidade explícita é declarada diretamente. Uma necessidade implícita é esperada no uso do produto, mesmo quando o usuário não a descreve. As necessidades abaixo constituem uma proposta de requisitos para o fluxo de acesso.

| Tipo | Necessidade | Interessado | Consequência se não for atendida |
| --- | --- | --- | --- |
| Explícita | Permitir que uma pessoa cadastrada entre com e-mail e senha válidos. | Usuário cadastrado | A pessoa não consegue utilizar os recursos da sua conta. |
| Explícita | Oferecer um formulário para criar uma conta com nome, e-mail e senha. | Novo usuário | A pessoa não consegue iniciar o cadastro. |
| Implícita | Identificar claramente qual formulário está em uso e quais dados devem ser preenchidos. | Usuário | A pessoa pode tentar cadastrar-se no formulário de login ou informar dados no campo errado. |
| Implícita | Impedir que uma tentativa com credenciais inválidas conceda acesso à conta. | Usuário e responsável pelo sistema | Uma conta pode ser acessada indevidamente. |

### Análise

Um sistema pode implementar as funções solicitadas e ainda apresentar baixa qualidade. Ter um botão de entrada, por exemplo, não garante que o usuário entenda quais informações precisa fornecer. Se a navegação entre login e cadastro for confusa, a função existe, mas o uso continua difícil. Também não basta permitir acesso com dados corretos: o sistema deve rejeitar credenciais inválidas para proteger as contas.

## Tarefa 2 Exploração da aplicação

**Data:** 01/12/2026.  
**Ambiente:** navegador, sem sessão autenticada, acessando [LocalEats](https://local-eats-unisenac.vercel.app/).  
**Método:** exploração da interface realizada pelo Codex com apoio de IA para esta atividade.

| Ação realizada | Resultado observado | Evidência |
| --- | --- | --- |
| Abrir o endereço inicial sem uma sessão autenticada. | O navegador chegou a `/static/login.html`, com o título “Entrar \| Local Eats”, campos de e-mail e senha e opções “Entrar” e “Criar Conta”. | [Tela de login](evidencias/01-login.jpg) |
| Selecionar “Criar Conta”. | O formulário de cadastro apresentou os campos “Nome Completo”, “E-mail” e “Senha”, além do botão “Registrar”. | [Formulário de cadastro](evidencias/02-cadastro.jpg) |
| Voltar para “Entrar” e preencher o e-mail com `teste@example.com`. | O formulário de login reapareceu e o campo exibiu o texto informado. | [E-mail preenchido](evidencias/03-email-preenchido.jpg) |

As ações verificaram apresentação, alternância e edição de campos. Não houve criação de conta nem envio de credenciais. A existência dos formulários não comprova o funcionamento da autenticação, a persistência do cadastro ou a segurança do sistema.

## Tarefa 3 Requisitos e características de qualidade

| ID | Requisito proposto | Característica | Justificativa | Como avaliar |
| --- | --- | --- | --- | --- |
| RQ01 | Ao selecionar “Criar Conta”, o sistema deve apresentar nome completo, e-mail, senha e a ação “Registrar”; ao selecionar “Entrar”, deve apresentar e-mail, senha e a ação de entrada. | Adequação funcional | Cada opção precisa exibir os elementos necessários à finalidade escolhida. | Alternar entre as duas opções e comparar os campos e as ações visíveis com o requisito. |
| RQ02 | Os campos e as ações de login e cadastro devem possuir identificação textual que permita reconhecer sua finalidade. | Usabilidade | Rótulos claros ajudam o usuário a escolher o fluxo e preencher os dados. | Verificar os rótulos e observar, em uma tarefa com usuários, se conseguem localizar login e cadastro sem ajuda. |
| RQ03 | Uma tentativa de autenticação com senha incorreta deve manter o usuário sem acesso à área autenticada. | Segurança | Conhecer um e-mail não deve ser suficiente para acessar sua conta. | Utilizar uma conta de teste autorizada, informar uma senha incorreta e verificar que nenhuma sessão válida foi criada. |

Na exploração, os elementos descritos em RQ01 e os rótulos de RQ02 foram observados. A facilidade de uso com pessoas e o requisito RQ03 precisam de avaliação específica. Nenhuma conclusão sobre proteção das contas pode ser obtida apenas das capturas.

## Uso de inteligência artificial

**Ferramenta:** ChatGPT por meio do Codex. A ferramenta apoiou a elaboração dos requisitos, a redação e a coleta das capturas. A estrutura das tarefas veio dos documentos do grupo; a exploração desta versão usou o fluxo de acesso. As descrições da interface foram comparadas com o estado visível do navegador. A verificação dos requisitos de autenticação permanece planejada na Atividade 3.
