**(This page is in Portuguese because it is intended for SAPOS final users)**

Este manual descreve o processo de inscrição online em disciplinas pelo SAPOS. Ele é composto por quatro partes:

- [Descrição Resumida do Processo](descrição-resumida-do-processo)
- [Configuração](#configuração)
- [Uso por Alunos](#uso-por-alunos)
- [Uso por Secretaria e Professores](#uso-por-secretaria-e-professores)

## Descrição Resumida do Processo

O procecsso de inscrição online em disciplinas em um período ocorre da seguinte forma:

1. A coordenação ou secretaria cadastra um Quadro de Horários para o período indicando período de inscrições e ajustes.

2. Durante o período de inscrições, alunos logam com seus usuários no SAPOS e selecionam as disciplinas em que desejam se inscrever.

3. Um pedido de inscrição é criado e fica disponível para Validação e Efetivação por orientadores e secretaria.

4. Orientadores podem validar ou invalidar os pedidos, indicando se concordam ou não com a escolha dos alunos.

5. A secretaria pode efetivar os pedidos, gerando inscrições no SAPOS.

Após a efetivação da inscrição em uma disciplina, alunos ainda podem solicitar a remoção da mesma, caso esteja em perído de inscrição ou de ajustes. Essa solicitação é feita pela própria página de inscrição e também gera pedidos que podem ser validades por orientadores e efetivados pela secretaria. A efetivação de um pedido de remoção de disciplina resulta na desinscrição.

## Configuração

Para realizar a inscrição online em disciplinas, existem três configurações básicas iniciais que precisam ser feitas antes do processo de inscrição:

- [Configuração do acesso de alunos](#configuração-do-acesso-de-alunos)
- [Configuração do período de inscrição e ajustes](#configuração-de-período-de-inscrição-e-ajustes)
- [Configuração de Turmas, Disciplinas, e Tipos de Disciplinas](#configuração-de-turmas-disciplinas-e-tipos-de-disciplinas)

Esta seção detalha como realizar essas configurações

### Configuração do acesso de alunos

Por padrão, matrículas de aluno no SAPOS não dão acesso ao sistema. Porém, para inscrição online em disciplinas, é necessário que eles possuam usuários com papel Aluno associados às suas matrículas.

O SAPOS pode ser configurado para criar automaticamente usuários para determinados tipos de matrícula. Para isto, acesse a tela "Tipos de Matrícula" e edite um tipo existente ou crie um tipo novo, marcando o campo "Com usuário", como na figura a seguir:

![<tela de edição de tipo de matrícula configurando a matrícula regular para ter usuários>](https://github.com/gems-uff/sapos/blob/master/wiki/matricula-com-usuario.png)

Após essa configuração, ao criar uma matrícula para um aluno com algum email, o sistema também criará um usuário para o aluno e enviará um email de boas vindas com um link para definição de senha:

![<email de convite para aluno>](https://github.com/gems-uff/sapos/blob/master/wiki/email-convite.png)

Em algumas situações pode ser que uma matrícula fique sem usuário. Isso pode ocorrer pela configuração do tipo de matrícula ter sido feita após a criação da matrícula ou pelo aluno não ter email cadastrado no momento de criação da matrícula. Para criar usuários para essas matrículas de uma vez, existe uma ação no topo da tela de matrícula:

![<tela de criação de usuários para matrículas>](https://github.com/gems-uff/sapos/blob/master/wiki/criar-usuarios-matriculas.png)

É possível usar condições de busca avançada na tela de matrícula para limitar a criação de usuários.

### Configuração do período de inscrição e ajustes

Alunos só podem realizar pedidos de inscrição e ajuste em disciplinas de um semestre em períodos configurados no sistema. Para a configuração desses períodos, acesse a tela "Disciplinas > Quadro de Horários" e adicione um novo quadro de horários com as datas desejadas:

![<tela de criação de quadro de horários>](https://github.com/gems-uff/sapos/blob/master/wiki/criar-quadro-horarios.png)

A escolha dessas datas pode ser feita da maneira que melhor atender ao programa:
- O uso padrão é ter um intervalo de inscrição em que alunos podem realizar pedidos de inscriçao e remoção de disciplinas livremente, seguido de uma pausa nas inscrições para a realização das efetivações pela scretaria, seguido de um período de ajustes onde alunos podem fazer novos pedidos.
- Caso o programa não queira ter período de ajustes pelo SAPOS, é possível repetir as datas de início e fim das inscrições.
- Caso o programa não queira ter um intervalo entre o período de inscrições e o período de ajustes, é possível usar a data de início das inscrições como data de início do período de ajustes.
- Caso o programa não queira permitir pedidos de remoção de disciplina durante a inscrição, é possível condigurar o quadro de horários para ter apenas perio de ajuste com adição de disciplinas, definindo a data de início de inscrição como sendo igual à data de fim de inscriçao, de início do período de ajustes, e de limite para remover disciplinas.

Se houver a necessidade, é possível editar essas datas após o período de inscrição para reabrir o período de inscrições do semestre.

### Configuração de Turmas, Disciplinas, e Tipos de Disciplinas

Por fim, para que a inscrição online seja realizada, é necessário criar turmas para o ano/semestre desejado.

Como descrito no [Manual do SAPOS](https://github.com/gems-uff/sapos/wiki/Manual-do-SAPOS), essa criação começa pela definição de Tipos de Disciplinas. É possível definir diversos tipos, com características diferentes. Para a inscrição online, três atributos são importantes:

- Aparecer no QH: alunos só podem se inscrever online em disciplinas que aparecem no quadro de horários.
- Permitir mais de uma iscrição: se o tipo de disciplina não permitir mais de uma inscrição, a inscrição online validará se o aluno já cursou a disciplina anteriormente.
- Criação de turmas por demanda: se esse atributo for marcado, ao invés de todas as possível turmas da disciplina serem criadas anteriormente pela coordenaçao/secretaria, alunos poderão se inscrever em disciplinas "sem turma", definindo professor desejado. Esse tipo de disciplina pode ser usado para disciplinas como Dissertação e Tese ou Estudo Orientado.

Após a definição do tipo da disciplina, é necessário ter as disciplinas cadastradas no sistema, definindo nome, código, crédito, carga horária e áreas de pesquisa.

Por fim, para cada disciplina cuja turma não seja criada sob demanda, é necessário criar turmas para o ano/semestre desejado, definindo professor e alocações de dia e hora. O horário da turma é validado pelo sistema durante a inscrição de alunos para evitar conflito de horários.

Após o cadastro das turmas, recomenda-se gerar um quadro de horários para o ano/semestre para a verificação de que está tudo configurado corretamente. Com isso, o processo de configuraçao está completo, e o sistema está pronto para a inscrição online por alunos durante o período definido.

## Uso por Alunos


## Uso por Secretaria e Professores