**(This page is in Portuguese because it is intended for SAPOS final users)**

Este manual descreve o processo de inscrição online em disciplinas pelo SAPOS. Ele é composto por cinco partes:

- [Descrição Resumida do Processo](#descrição-resumida-do-processo)
- [Configuração](#configuração)
- [Uso por Alunos](#uso-por-alunos)
- [Uso por Orientadores](#uso-por-orientadores)
- [Uso por Secretaria](#uso-por-secretaria)

## Descrição Resumida do Processo

O processo de inscrição online em disciplinas em um período ocorre da seguinte forma:

1. A coordenação ou secretaria cadastra um Quadro de Horários para o período indicando período de inscrições e ajustes.

2. Durante o período de inscrições, alunos logam com seus usuários no SAPOS e selecionam as disciplinas em que desejam se inscrever.

3. Um pedido de inscrição é criado e fica disponível para Validação e Efetivação por orientadores e secretaria.

4. Orientadores podem validar ou invalidar os pedidos, indicando se concordam ou não com a escolha dos alunos.

5. A secretaria pode efetivar os pedidos, gerando inscrições no SAPOS.

Após a efetivação da inscrição em uma disciplina, alunos ainda podem solicitar a remoção da mesma, caso esteja em perído de inscrição ou de ajustes. Essa solicitação é feita pela própria página de inscrição e também gera pedidos que podem ser validades por orientadores e efetivados pela secretaria. A efetivação de um pedido de remoção de disciplina resulta na desinscrição.

## Configuração

Para realizar a inscrição online em disciplinas, existem três configurações básicas iniciais que precisam ser feitas antes do processo de inscrição:

- [Configuração do acesso de alunos](#configuração-do-acesso-de-alunos)
- [Configuração do período de inscrição e ajustes](#configuração-do-período-de-inscrição-e-ajustes)
- [Configuração de Turmas, Disciplinas, e Tipos de Disciplinas](#configuração-de-turmas-disciplinas-e-tipos-de-disciplinas)

Esta seção detalha como realizar essas configurações

### Configuração do acesso de alunos

Por padrão, matrículas de aluno no SAPOS não dão acesso ao sistema. Porém, para inscrição online em disciplinas, é necessário que eles possuam usuários com papel Aluno associados às suas matrículas.

O SAPOS pode ser configurado para criar automaticamente usuários para determinados tipos de matrícula. Para isto, acesse a tela "Tipos de Matrícula" e edite um tipo existente ou crie um tipo novo, marcando o campo "Com usuário", como na figura a seguir:

![<tela de edição de tipo de matrícula configurando a matrícula regular para ter usuários>](https://github.com/gems-uff/sapos/blob/main/wiki/matricula-com-usuario.png)

Após essa configuração, ao criar uma matrícula para um aluno com algum email, o sistema também criará um usuário para o aluno e enviará um email de boas vindas com um link para definição de senha:

![<email de convite para aluno>](https://github.com/gems-uff/sapos/blob/main/wiki/email-convite.png)

Em algumas situações pode ser que uma matrícula fique sem usuário. Isso pode ocorrer pela configuração do tipo de matrícula ter sido feita após a criação da matrícula ou pelo aluno não ter email cadastrado no momento de criação da matrícula. Para criar usuários para essas matrículas de uma vez, existe uma ação no topo da tela de matrícula:

![<tela de criação de usuários para matrículas>](https://github.com/gems-uff/sapos/blob/main/wiki/criar-usuarios-matriculas.png)

É possível usar condições de busca avançada na tela de matrícula para limitar a criação de usuários.

### Configuração do período de inscrição e ajustes

Alunos só podem realizar pedidos de inscrição e ajuste em disciplinas de um semestre em períodos configurados no sistema. Para a configuração desses períodos, acesse a tela "Disciplinas > Quadros de Horários" e adicione um novo quadro de horários com as datas desejadas:

![<tela de criação de quadro de horários>](https://github.com/gems-uff/sapos/blob/main/wiki/criar-quadro-horarios.png)

A escolha dessas datas pode ser feita da maneira que melhor atender ao programa:
- O uso padrão é ter um intervalo de inscrição em que alunos podem realizar pedidos de inscriçao e remoção de disciplinas livremente, seguido de uma pausa nas inscrições para a realização das efetivações pela secretaria, seguido de um período de ajustes onde alunos podem fazer novos pedidos.
- Caso o programa não queira ter período de ajustes pelo SAPOS, é possível repetir as datas de início e fim das inscrições.
- Caso o programa não queira ter um intervalo entre o período de inscrições e o período de ajustes, é possível usar a data de início das inscrições como data de início do período de ajustes.
- Caso o programa não queira permitir pedidos de remoção de disciplina durante a inscrição, é possível condigurar o quadro de horários para ter apenas período de ajuste com adição de disciplinas, definindo a data de início de inscrição como sendo igual à data de fim de inscriçao, de início do período de ajustes, e de limite para remover disciplinas.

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

Durante o período de inscrição de disciplinas, alunos podem logar com seus usuários para realizar a inscrição. Aparece uma opção na página de alunos:

![<tela de visualização de matrículo por aluno>](https://github.com/gems-uff/sapos/blob/main/wiki/inscricao-aberta.png)

Ao entrar nessa opção, são exibidas todas as turmas cadastradas no período, considerando as regras de aparecer no quadro de horários. Os alunos podem escolher as disciplinas e enviar uma mensagem:

![<tela de inscrição em disciplinas>](https://github.com/gems-uff/sapos/blob/main/wiki/inscricao-selecao.png)

Note que o campo de professor em Dissertação e Tese é um campo de seleção. Isso ocorre pois a disciplina foi cadastrada como sendo sob demanda e nenhuma turma foi cadastrada para ela.

Ao enviar, o sistema valida as seleções verificando se tem conflito de horário ou se a disciplina foi cursada anteriormente e exibe os erros:

![<tela de inscrição em disciplinas com erros>](https://github.com/gems-uff/sapos/blob/main/wiki/inscricao-validacao.png)

Ao corrigir os erros e enviar novamente, o pedido é salvo e tanto o orientador quanto o aluno recebem notificações por email.  Em seguida, é necessário esperar validações de orientadores e/ou efetivações da secretaria.

Após validações e efetivações, se ainda estiver no período de inscrições ou ajustes, alunos podem abrir a página de inscrição e fazer edições, adicionando novos pedidos de disciplinas, removendo pedidos existentes, ou solicitando a remoção de pedidos efetivados:

![<tela de inscrição após validações e efetivações>](https://github.com/gems-uff/sapos/blob/main/wiki/inscricao-edicao.png)

Para remover alguma solicitação de adição de disciplina ou solicitar a remoção de pedidos efetivados, basta desmarcar as disciplinas na tela de inscrição. Solicitações não efetivadas são prontamente removidas do pedido. Solicitações que já haviam sido efetivadas passam novamente pelo processo de validação por orientadores/efetivação por secretaria para decidirem se a remoção pode ser realizada. A visualização do pedido de inscrição exibe quais remoções foram solicitadas:

![<tela de inscrição após solicitação de remoção>](https://github.com/gems-uff/sapos/blob/main/wiki/inscricao-remocao.png)

**Troca de turma.** Em disciplina que só admite uma inscrição, o aluno já inscrito pode trocar de turma (por exemplo, de professor, numa disciplina sob demanda) numa só gravação: desmarca a turma atual e escolhe a nova. O pedido passa a ter a remoção da turma atual e a adição da nova, e a secretaria efetiva as duas. Enquanto a remoção não é efetivada, o aluno continua inscrito na turma atual.


## Uso por Orientadores

Quando um aluno realiza um pedido de inscrição, seus orientadores recebem um e-mail notificando o pedido e a página inicial do SAPOS no usuário do orientador exibe a pendência de validação:

![<tela de pendências de orientadores>](https://github.com/gems-uff/sapos/blob/main/wiki/inscricao-pendencia-orientador.png)

Os pedidos de inscrição de disciplina podem estar em 4 estados: Inválido, Solicitado, Válido, ou Efetivado. Orientadores podem alterar o estado para indicar se o pedido está Válido ou Inválido, mas não podem Efetivar inscrições. Enquanto algum pedido de disciplina estiver com estado Solicitado, 
o pedido do orientando continuará aparecendo como pendência para o orientador.

Ao clicar na ação do pedido de inscrição, aparece o seguinte formulário com opções de escolher o estado de cada disciplina e uma caixa de texto para a comunicação com o aluno:

![<formulário de validação de pedido de inscrição>](https://github.com/gems-uff/sapos/blob/main/wiki/inscricao-validacao-orientador.png)

*Atenção:* como alunos podem solicitar a remoção de inscrições efetivadas, a coluna "Ação" indica se o pedido é de adição de disciplina ou de remoção. Orientadores podem validar ambos os pedidos.

Se a gravação for recusada, o formulário volta com as escolhas feitas, um aviso no alto e, abaixo de cada disciplina que impediu a gravação, o motivo. Isso vale também para disciplinas que não foram alteradas: o formulário confere todas, e uma disciplina que deixou de valer (por exemplo, já cursada com aprovação depois do pedido) pode ser marcada como Inválida. Nenhum e-mail é enviado quando a gravação é recusada.

## Uso por Secretaria

Para que pedidos de inscrição em disciplinas de fato se tornem inscrições em disciplinas, a secretaria precisa efetivar esses pedidos. A [página de pendências](https://github.com/gems-uff/sapos/wiki/Manual-do-SAPOS#principal) da Secretaria exibe todos os pedidos que estão sem decisão (situaçao Solicitada) ou válidos.

![<tela de pendências da secretaria>](https://github.com/gems-uff/sapos/blob/main/wiki/inscricao-pendencia-secretaria.png)

*Atenção:* como alunos podem solicitar a remoção de inscrições efetivadas, a coluna "Ação" indica se o pedido é de adição de disciplina ou de remoção. Ambas as ações dependem da atuação da secretaria efetivando para que sejam concretizadas.

Efetivações podem ser feitas individualmente por disciplina, através dos ícones que aparecem na lateral de cada disciplina. Ou em conjunto por meio da ação "Efetivar lista".

![<Efetivar lista de disciplinas>](https://github.com/gems-uff/sapos/blob/main/wiki/inscricao-efetivar-lista.png)

Essa lista pode ser filtrada por meio das condições de busca. Para isso, abra o formulário de busca, adicione as condições desejadas, realize a busca, e abra a ação de "Efetivar lista" em seguida. Se ela estiver aberta antes da execução da busca, é recomendável que feche e abra novamente após a realização da busca. Por fim, clique em "Efetivar" para que as inscrições em disciplinas sejam criadas.

![<Efetivar lista de disciplinas com busca>](https://github.com/gems-uff/sapos/blob/main/wiki/inscricao-efetivar-lista-busca.png)

Ao final, a ação informa quantas inscrições foram efetivadas e lista as disciplinas que não puderam ser efetivadas, com o aluno, a turma e o motivo de cada uma. Essas continuam na situação em que estavam.

**Troca de turma.** Quando o pedido traz a remoção da turma atual e a adição da nova na mesma disciplina, a remoção precisa ser efetivada antes da adição. "Efetivar lista" já faz isso nessa ordem. No formulário do pedido, as duas podem ser efetivadas juntas, mas, se a gravação for recusada pedindo para gravar primeiro o pedido que retira a inscrição, efetive a remoção, grave, e depois efetive a adição. O mesmo vale para desfazer uma troca já efetivada: primeiro a adição deixa de ser Efetivada, depois a remoção.

