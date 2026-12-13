**(This page is in Portuguese because it is intended for SAPOS final users)**

O SAPOS é o Sistema de Apoio à Pós-Graduação, desenvolvido pela Universidade Federal Fluminense. Seu objetivo é facilitar a gerência de dados acadêmicos de cursos de pós-graduação, tais como matrículas, orientações, bolsas, disciplinas, credenciamentos, entre outros.  

As funcionalidades do SAPOS estão agrupadas por afinidade em diversas abas. Abaixo, agrupamos as funcionalidades da mesma forma em que elas aparecem na interface do SAPOS. 

A maior parte das datas no SAPOS é informada com mês e ano apenas. Os campos que pedem o dia, como a data de defesa e a data de expedição da identidade, trazem um calendário. Nas datas de mês e ano, assume-se o primeiro dia do mês para datas iniciais e o último dia do mês para datas finais, exceto para bolsas. Em bolsas, as datas iniciais assumem o primeiro dia do mês, e as datas limite de alocação, data de fim da bolsa, e data de fim de alocação da bolsa assumem o último dia do mês.    

Para cada tipo de informação mantida pelo SAPOS existe uma opção de busca simples. Em algumas telas mais importantes, existe a opção de busca avançada que é capaz de cruzar diversas informações. Sempre que essa opção existir para alguma tela, ela estará explicitada abaixo. 

## PRINCIPAL ##

**PÁGINA INICIAL**

A página que aparece depois do login depende do papel do usuário. Administrador, coordenação, secretaria e professor vão para a tela de Pendências. O aluno vai para a página de uma das suas matrículas cujo tipo de matrícula tem **Com usuário** marcado, com preferência para a que não tem desligamento e, depois, para a de admissão mais recente. No menu Principal do aluno aparece um item para cada uma dessas matrículas, com o número da matrícula. Usuário com papel desconhecido vê só uma mensagem de boas-vindas.

A página da matrícula mostra ao aluno o nome, a data de admissão e a área de concentração, e abaixo os blocos Desligamento, Disciplinas, Orientações, Etapas, Prorrogações, Trancamentos e Bolsas, cada um quando há registro daquele tipo. O bloco Declarações aparece sempre e oferece o boletim, o histórico (depois da defesa aprovada) e as declarações marcadas como "Pode ser gerada pelo aluno" (veja DECLARAÇÕES, em Informativos). Enquanto o período de inscrição ou de ajustes estiver aberto e a matrícula não tiver desligamento, a página traz também o link para a inscrição online em disciplinas. Se a matrícula estiver trancada no semestre, aparece no lugar do link um aviso para procurar a secretaria. A inscrição online está descrita no [Manual de Inscrição Online em Disciplinas](https://github.com/gems-uff/sapos/wiki/Manual-de-Inscrição-Online-em-Disciplinas).

![<página da matrícula vista pelo aluno, com o aviso da inscrição online aberta e os blocos Disciplinas, Orientações, Etapas, Bolsas e Declarações>](https://github.com/gems-uff/sapos/blob/main/wiki/pagina-inicial-aluno.png)

**PAPEL EM USO**

Um usuário pode ter mais de um papel, mas o SAPOS aplica as permissões de um papel por vez. Quem tem dois ou mais papéis escolhe o papel em uso numa lista no cabeçalho, à direita. Ao trocar, o sistema volta à página inicial, já com as permissões e o menu do papel escolhido.

![<cabeçalho com a lista de papel em uso, à direita, de um usuário com os papéis Coordenação e Professor>](https://github.com/gems-uff/sapos/blob/main/wiki/papel-em-uso.png)

**PENDÊNCIAS**

A tela de Pendências reúne o que espera uma ação do usuário. Cada lista abaixo só aparece quando tem algum item, e cada uma tem um link para a tela completa correspondente. Sem nenhuma, a tela mostra "Nenhuma pendência encontrada.".

* Pedidos de inscrição dos orientandos com alguma disciplina na situação Solicitada. Aparece para o professor.
* Pedidos de inscrição em disciplina nas situações Solicitada e Válida, à espera da efetivação. Aparece para coordenação e secretaria.
* Candidaturas de processo seletivo cuja fase atual espera uma avaliação do próprio usuário. Aparece para administrador, coordenação, secretaria e professor.
* Turmas do semestre corrente com algum aluno na situação Incompleto, contando só as disciplinas cujo tipo tem "Aparecer no QH" marcado. A lista começa a aparecer sete dias antes da Data de Fim do Período Letivo cadastrada no quadro de horários do semestre, e mostra em vermelho a Data Limite para Lançamento de Notas. Coordenação e secretaria veem todas as turmas, exceto o usuário que tem professor vinculado, que vê só as turmas desse professor qualquer que seja o papel em uso. O professor vê as próprias, e só quando a variável professor_login_can_post_grades permite que ele lance notas. O administrador não vê essa lista.

O fluxo dos pedidos de inscrição está no [Manual de Inscrição Online em Disciplinas](https://github.com/gems-uff/sapos/wiki/Manual-de-Inscrição-Online-em-Disciplinas), e o das candidaturas no [Manual de Seleção de Alunos](https://github.com/gems-uff/sapos/wiki/Manual-de-Seleção-de-Alunos).

![<tela de Pendências de um professor, com os pedidos de inscrição dos orientandos, a candidatura que espera a avaliação dele e as turmas com alunos na situação Incompleto>](https://github.com/gems-uff/sapos/blob/main/wiki/pendencias-professor.png)

## ALUNOS ##

**NÍVEIS**

Um nível é basicamente um tipo de curso. Por default, o SAPOS já cria os níveis graduação, especialização, mestrado e doutorado. No entanto, os nomes dos níveis são configuráveis (basta excluir estes e adicionar outros). Uma matrícula sempre está associada a um nível. 

**TIPOS DE MATRÍCULA**

Uma matrícula está associada a um tipo de matrícula. O SAPOS, por default, já cria os seguintes tipos de matrícula: Avulso, Especial, Regular. Por default, nenhum tipo de matrícula dá acesso à alunos ao sistema, mas é possível configurar o campo **Com usuário** para indicar que alunos com matrículas de algum dos tipos especificados poderão ter um usuário para acessar o sistema.

![<tela de edição de tipo de matrícula configurando a matrícula regular para ter usuários>](https://github.com/gems-uff/sapos/blob/main/wiki/matricula-com-usuario.png)

**ALUNOS**

Existe uma separação entre os conceitos de aluno e matrícula. O aluno contém as informações pessoais do aluno (como nome, filiação, endereço, formação passada, etc.). Um aluno pode ter diversas matrículas ao longo do tempo. 

**MATRÍCULAS**

Uma matrícula associa um aluno a uma matrícula no curso. As principais informações são a data de admissão, nível, tipo de matrícula e título da dissertação/tese. Diversas outras informações relacionam-se com a matrícula, como por exemplo: quais são as bolsas que esse aluno já teve, quem é o professor que o orienta, quais as disciplinas que ele já cursou, quais as etapas que ele já concluiu, quais prorrogações ele pediu e se ele já foi desligado do curso ou continua ativo.

_Usuários de Alunos:_ ao criar uma matrícula, se o tipo da matrícula permitir que aluno tenha usuário e se o aluno tiver um email cadastrado,  o sistema também criará um usuário para o aluno e enviará um email de boas vindas com um link para a definição de senha.

![<email de convite para aluno>](https://github.com/gems-uff/sapos/blob/main/wiki/email-convite.png)

O campo de email do aluno aceita mais de um endereço, separados por espaço, vírgula ou ponto e vírgula, e cada endereço novo ou alterado tem de ser válido. O usuário do aluno é criado com o primeiro deles.

Em algumas situações pode ser que uma matrícula fique sem usuário. Isso pode ocorrer pela configuração do tipo de matrícula ter sido feita após a criação da matrícula ou pelo aluno não ter email cadastrado no momento de criação da matrícula. Para criar usuários para essas matrículas de uma vez, existe uma ação no topo da tela de matrícula:

![<tela de criação de usuários para matrículas>](https://github.com/gems-uff/sapos/blob/main/wiki/criar-usuarios-matriculas.png)

As condições de busca indicadas a seguir podem ser usadas para limitar a criação de usuários.

_Busca Avançada:_ a busca avançada de matrícula é apresentada abaixo. Ela permite buscar por etapas atrasadas em uma determinada data. Por exemplo, eu poderia querer saber quais alunos precisam pedir banca até Julho de 2013. Para isso, basta eu consultar por etapa atrasada "pedido de banca" em Agosto de 2013 (note que os nomes das etapas são configuráveis).

![<tela de busca avançada de matrícula>](https://github.com/gems-uff/sapos/blob/main/wiki/busca-matricula.png)

_Emissão de Histórico:_ o histórico escolar do aluno contém as disciplinas cursadas com aproveitamento pelo aluno. É o documento que normalmente é entregue ao aluno quando ele conclui o curso. Além disso, ele contém dados sobre a defesa da dissertação/tese, como título, data e composição da banca.  

_Emissão de Boletim:_ o boletim contém as disciplinas cursadas pelo aluno, com informações adicionais como total de créditos por período e CR por período. Ele contém as reprovações e disciplinas incompletas (ou seja, que estão sendo cursadas atualmente). 

_Inscrição em Disciplinas:_ a secretaria pode usar a tela de matrículas para realizar a inscrição em disciplinas daquele aluno. Isso é útil pois é possível cadastrar todas as inscrições em disciplinas de um mesmo aluno de uma única vez.  

_Emissão de Relatório:_ qualquer busca que seja feita na tela de matrículas pode ser materializada em um relatório em PDF que contém o número da matrícula, nome do aluno, data de admissão e data de desligamento. Basta usar o botão "Gerar Relatório" após efetuar uma busca. 

**TRANCAMENTOS**

O trancamento suspende a matrícula por um ou mais semestres. Para cadastrá-lo, informa-se a matrícula, o ano e o semestre em que o trancamento começa e o número de semestres. Os trancamentos também podem ser cadastrados na tela de matrícula. O SAPOS recusa o trancamento que começa antes da data de admissão, o que avança além da data de desligamento de uma matrícula desligada por razão com Julgamento da Tese "Aprovado" e o que cobre um período em que a matrícula já tem inscrição em turma ("existem inscrições no período trancado"). No sentido inverso, também não aceita inscrição em turma de semestre trancado.

Ao salvar um trancamento, os pedidos de inscrição online da matrícula em todos os semestres que ele cobre ficam com as disciplinas na situação Inválida, exceto a remoção já efetivada, que continua Efetivada: o aluno saiu da turma, e a inscrição não pode voltar no período trancado. Os prazos das etapas cujo tipo tem "Prorrogar com Trancamentos" marcado crescem tantos semestres quantos forem os trancados. O boletim e o histórico listam os trancamentos sob o título TRANCAMENTOS.

_Busca Avançada:_ pode-se buscar por número de matrícula e pela opção "Atualmente Trancado?", que separa os trancamentos em curso hoje dos demais. Na busca avançada de matrículas, o campo "Possui trancamento?" encontra as matrículas que têm trancamento, e a opção "Atualmente?" ao lado dele restringe a busca às que estão trancadas hoje ou às que não estão.

![<lista de trancamentos com a busca aberta, mostrando os campos Matrícula e Atualmente Trancado?>](https://github.com/gems-uff/sapos/blob/main/wiki/trancamentos.png)

**RAZÕES DE DESLIGAMENTO** 

Uma matrícula, após certo tempo, terá um desligamento associado. Isso ocorre quando o aluno termina o curso ou quando desiste do curso, por exemplo. As razões de desligamento são configuráveis. Por default, o SAPOS já cria as seguintes razões de desligamento: Defesa, Rendimento, Desistência, Prazo, Especial => Regular. Outras podem ser adicionadas, conforme a necessidade do programa de pós-graduação. Em cada razão de desligamento, é possível escolher se, caso um aluno tenha sido desligado por aquele motivo, o nome do orientador deve ou não aparecer no histórico escolar. Por exemplo, pode ser desejável que o nome do orientador só apareça se o aluno tiver sido desligado por titulação. 

A razão de desligamento tem também o campo Julgamento da Tese, com as opções "Aprovado", "Reprovado" e "--". Professores e alunos só emitem o histórico de matrícula desligada por razão com Julgamento da Tese "Aprovado". Administrador, coordenação e secretaria emitem o de qualquer matrícula.

**DESLIGAMENTOS**

Aqui cadastram-se os desligamentos: matrícula, data (mês e ano), motivo do desligamento (uma das razões de desligamento) e uma observação opcional. O desligamento também pode ser cadastrado na tela de matrícula. O SAPOS recusa o desligamento com data anterior à data de admissão e o de matrícula que tem bolsa ativa na data do desligamento ("possui uma bolsa ativa na data de desligamento"). Se a matrícula tem orientador, ela precisa ter, no mês do desligamento, algum orientador com credenciamento vigente no nível da matrícula. Essa conferência só deixa de ser feita quando a variável enable_advisor_accreditation_validation vale no.

![<lista de desligamentos com matrícula, motivo, data e observação>](https://github.com/gems-uff/sapos/blob/main/wiki/desligamentos.png)

_Busca Avançada:_ pode-se buscar por número de matrícula, nível, data e motivo do desligamento. A busca por data traz os desligamentos dos doze meses que começam no mês informado.


## PROFESSORES ##

**PROFESSORES**

O SAPOS permite cadastrar professores que atuam como orientadores dos alunos, mesmo que eles não sejam credenciados no programa de pós-graduação. Para controlar os professores que estão credenciados, existe a funcionalidade de credenciamento. O cadastro de professor também é utilizado para cadastrar pessoas que participaram de bancas de mestrado ou doutorado. 

_Formulário do professor:_ Nome e CPF são obrigatórios, e o CPF não pode repetir o de outro professor. E-mail e Matrícula podem ficar em branco, mas também não se repetem entre professores. O E-mail é gravado sem espaços em volta, e o novo ou alterado tem de ser um endereço válido ("E-mail não é válido"). Os demais dados pessoais são Sexo, Estado Civil, Data de Nascimento, Residência (país, estado e cidade, em listas encadeadas), Bairro, Logradouro, CEP, 1º Telefone, 2º Telefone, os dados da identidade (Número da identidade, Órgão Expeditor, Local de Expedição e Data de expedição da Identidade), Siape, Bolsas e Observações. A titulação ocupa quatro campos: Nível de Titulação, escolhido entre os níveis cadastrados, Instituição de Titulação, País de Titulação e Data de Titulação.

Quatro subformulários completam o cadastro:

* Áreas de Pesquisa: a escolha oferece só as áreas com "Área de Pesquisa Ativa" marcada, e a mesma área não entra duas vezes no professor.
* Linhas de Pesquisa: a linha tem de pertencer a uma das áreas do professor. No cadastro de um professor novo, o SAPOS recusa a área e a linha incluídas no mesmo envio. Salva-se primeiro o professor com as áreas e, depois, na edição, acrescentam-se as linhas.
* Afiliações: as instituições a que o professor pertence ao longo do tempo, cada uma com Instituição, Data de início (obrigatória) e Data de fim. Duas afiliações do mesmo professor não podem ter períodos sobrepostos ("Já existe uma afiliação deste professor que se sobrepõe a este período"), mas uma pode começar no dia em que a anterior termina. Encerrar a afiliação em curso e abrir a nova cabe num único envio.
* Credenciamentos: Nível, Data de credenciamento e Data de término do credenciamento, com as regras descritas em CREDENCIAMENTOS.

![<formulário do professor, com os dados pessoais, a titulação e os subformulários Áreas de Pesquisa, Linhas de Pesquisa, Afiliações e Credenciamentos>](https://github.com/gems-uff/sapos/blob/main/wiki/professor-formulario.png)

O formulário não tem campo de usuário. O professor é ligado a um usuário na tela de Usuários. Com o vínculo feito, alterar o nome do professor altera também o nome do usuário, e, quando o usuário confirma a troca do próprio email, o endereço novo passa para o cadastro do professor. O caminho inverso não existe: mudar o E-mail no formulário do professor não muda o do usuário. Ao excluir um professor, o usuário ligado a ele perde o papel Professor e, se ficar sem nenhum papel, recebe o papel Desconhecido.

Administrador, coordenação e secretaria cadastram e alteram professores. O professor só consulta.

_Cálculo de Pontos de Orientação:_ No link "Visualizar" dessa tela, é possível obter a lista das orientações ativas de cada professor. Ao lado de cada matrícula que está sendo orientada por aquele professor aparece um valor que pode ser 0,5 ou 1,0. Trata-se dos pontos de orientação. Sempre que houver um co-orientador credenciado para aquela matrícula, é atribuído 0,5 pontos de orientação para cada orientador. Sempre que não houver co-orientador, ou que o co-orientador não seja credenciado em nenhum nível, é atribuído 1,0 ponto de orientação para o orientador credenciado. A figura abaixo mostra um exemplo. 

![<tela de pontos de orientação>](https://github.com/gems-uff/sapos/blob/main/wiki/pontos-orientacao.png)  

A partir da versão 3.0.0, é possível trocar esses valores na tela de Configurações/Variáveis (veja os nomes das variáveis nesse manual, na parte específica que fala sobre a tela de variáveis). Portanto, se no seu programa de pós se deseja contar sempre 1, independente de haver ou não co-orientador, basta trocar o valor da variável correspondente na tela de configurações. Essa tela é acessível apenas a usuários com perfil de ADMINISTRADOR.  

**ORIENTAÇÕES**

É possível cadastrar orientações na tela de orientação informando o nome do orientador, o número da matrícula e se aquele é o orientador principal daquela matrícula. Note que matrículas que possuem mais de um orientador podem ser cadastradas mais de uma vez nessa tela. Para facilitar, existe um atalho para essa funcionalidade na tela de matrícula. Lá é possível adicionar todos os orientadores de uma determinada matrícula de uma vez só.   

_Busca Avançada:_ a busca avançada de orientações permite cruzar informações como o nome do orientador, se a orientação está ativa ou não (entende-se por orientação ativa toda aquela em que não existe um desligamento associado à matrícula do orientando), nome do aluno, entre outros. 

_Emissão de Relatório:_ qualquer busca que seja feita na tela de orientações pode ser materializada em um relatório em PDF que contém o nome do professor, número da matrícula que ele orienta, nome do aluno e nível. Basta usar o botão "Gerar Relatório" após efetuar uma busca.

**CREDENCIAMENTOS**

Para separar os professores que são credenciados dos que não são, deve-se cadastrar a informação de credenciamento. Para adicionar um credenciamento informa-se o nome do professor, o nível em que ele está credenciado e a data de credenciamento. Como exemplo, um professor pode estar credenciado para orientar apenas mestrado, e outro pode estar credenciado para orientar mestrado e doutorado. Nesse último caso, adiciona-se a informação de credenciamento duas vezes: uma para mestrado, e outra para doutorado. Os credenciamentos também podem ser editados no formulário do professor. Quando um professor é descredenciado, preenche-se a data de término do credenciamento, e o histórico fica preservado. Se ele for credenciado de novo, adiciona-se um novo credenciamento, com a nova data. Dois credenciamentos do mesmo professor no mesmo nível não podem ter períodos que se sobreponham. As orientações antigas dele continuam preservadas, uma vez que ele continua existindo como professor. 

**BANCAS**

Cada registro dessa tela, com a matrícula e o professor, diz que esse professor participou da banca daquela matrícula. Para uma banca com quatro membros, cadastram-se quatro registros. O mesmo professor não pode constar duas vezes na banca da mesma matrícula. A banca também pode ser preenchida na tela de matrícula, no campo Banca Avaliadora, e é ela que o histórico escolar mostra como composição da banca. A busca avançada filtra por professor.

![<lista de participações em bancas, com um registro por professor de cada banca>](https://github.com/gems-uff/sapos/blob/main/wiki/bancas.png)

**COORDENAÇÕES DE PROJETOS**

Registra os projetos com financiamento coordenados pelos professores do programa. Os campos são Título, Ano de Início, Ano de Término, Coordenador (o professor), Tipo de financiamento ("Público" ou "Privado"), Financiador (por exemplo, uma agência de fomento ou o nome de uma empresa) e Valor total. Só o Ano de Término é opcional, e ele não pode ser menor que o Ano de Início.

O professor, com o próprio usuário, cadastra os projetos que coordena, e o campo Coordenador já vem preenchido com o nome dele, sem poder ser trocado. Ele vê os projetos de todos os professores, mas só altera e exclui os seus. Administrador, coordenação e secretaria cadastram e alteram projetos de qualquer professor.

![<lista de coordenações de projetos vista por um professor, que só altera e exclui os próprios projetos>](https://github.com/gems-uff/sapos/blob/main/wiki/coordenacoes-projetos.png)

**AVALIAÇÃO QUADRIENAL - 4N**

Nessa tela cada professor indica os artigos que considera mais relevantes na sua produção do quadriênio, ordenados de 1 a 8. Cada artigo tem:

* Avaliação quadrienal - 4N: o quadriênio a que o artigo se refere. No cadastro de um artigo novo, o campo vem preenchido com o valor da variável quadrennial_period.
* Professor: o dono da lista.
* Referência completa e DOI ou ISSN ou Sigla Evento, que a tela sugere copiar do Lattes.
* Relevância: a posição do artigo na lista, de 1 (o mais relevante) a 8. Um professor não pode repetir a mesma relevância no mesmo quadriênio.
* Tipo: "Periódico" ou "Conferência".
* Autores docentes da Pós, Autores discentes da Pós ou egressos (escolhidos entre os professores e alunos cadastrados) e Outros autores, separados por ponto e vírgula.
* Uma lista de aspectos que justificam a escolha do artigo, para marcar (valor quantitativo do fórum, lista de referência internacional, número de citações, receptividade nacional e internacional, representatividade nacional, contribuição científica, tecnológica, de inovação ou social), um campo de texto para outro aspecto, a justificativa das marcações e um campo livre para outras observações.

Referência completa, DOI ou ISSN ou Sigla Evento, Tipo, Relevância e a justificativa são obrigatórios.

Quando o professor cadastra um artigo com o próprio usuário, os campos Professor e Avaliação quadrienal - 4N aparecem preenchidos e não podem ser alterados por ele. Ele vê os artigos de todos os professores, mas só altera e exclui os seus, inclusive os autores. Administrador, coordenação e secretaria podem escolher o professor e o quadriênio de qualquer artigo. A lista vem ordenada pelo quadriênio, do mais recente ao mais antigo, depois pelo professor e pela relevância.

![<formulário de artigo da avaliação quadrienal aberto por um professor, com o quadriênio e o professor já preenchidos e fixos>](https://github.com/gems-uff/sapos/blob/main/wiki/avaliacao-quadrienal-formulario.png)

## BOLSAS ##

**AGÊNCIAS DE FOMENTO**

Agências de fomento que fornecem bolsas aos alunos do programa. O SAPOS já cria algumas por default. 

**TIPOS DE BOLSA**

Cada agência de fomento tem alguns tipos de bolsa com especificidades. Esse tipos podem ser cadastrados nessa tela. O SAPOS já cadastra alguns tipos por default, como por exemplo "DS" para bolsas da agência de fomento "CAPES". 

**BOLSAS**

Aqui devem ser incluídas todas as bolsas de que o Programa de Pós-Graduação dispõe para alocar para seus alunos. Cada bolsa deve receber um número (por exemplo "CAPESMDS01") que será usado para fazer referência a essa bolsa. Uma bolsa tem uma data de início (que é quando ela foi concedida pela agência de fomento ao programa) e uma data de fim. A data de fim deve ficar em branco se a bolsa foi concedida sem prazo específico para o programa, ou seja, se ela puder ser alocada a várias alunos ao longo de sua vida útil.  

_Busca Avançada:_ pode-se buscar por número de bolsa, data de início, data de fim, agência de fomento, tipo de bolsa e nível. Na versão 3.0.0, foi adicionada a busca por bolsa disponível em uma determinada data. Isso é útil, por exemplo, para saber quais bolsas estarão disponíveis a partir de Março de 2014.  

_Emissão de Relatório:_ qualquer busca que seja feita na tela de bolsas pode ser materializada em um relatório em PDF que contém o número da bolsa, nível, agência, tipo, data de início e data de fim. Basta usar o botão "Gerar Relatório" após efetuar uma busca.


**ALOCAÇÃO DE BOLSAS**

Normalmente, uma bolsa pode ser alocada a diversos alunos ao longo de sua vida útil. Ao criar uma alocação de bolsa, deve-se informar o número de matrícula, o número da bolsa, a data de início e a data limite de concessão da bolsa. Quando a bolsa terminar (ou se o aluno desistir da bolsa), deve-se editar essa alocação de bolsa e adicionar a data de fim da bolsa. O SAPOS faz algumas validações importantes. A Figura abaixo mostra duas alocações, em momentos diferentes, para uma mesma bolsa. O SAPOS permite isso.

![<alocação ok>](https://github.com/gems-uff/sapos/blob/main/wiki/alocacao-ok.png)

Caso alguém tente fazer alocações sobrepostas da mesma bolsa, o SAPOS emite mensagem de erro e não permite o cadastro. A Figura abaixo mostra um exemplo. 

![<alocação com erro>](https://github.com/gems-uff/sapos/blob/main/wiki/alocacao-errada1.png)

Outra fonte de erro acontece ao tentar alocar uma bolsa que ultrapassa a data de início ou de fim cadastrada para aquela bolsa. A Figura abaixo mostra dois exemplos de alocações inválidas. 

![<alocação com erro>](https://github.com/gems-uff/sapos/blob/main/wiki/alocacao-errada2.png)

É possível também fazer o cadastro de alocação de bolsa diretamente na tela de matrícula. Ali, as mesmas verificações são realizadas. 

_Suspensões:_ ao editar uma alocação de bolsa já cadastrada, o campo Suspensões permite registrar os períodos em que a bolsa ficou suspensa. Cada suspensão tem data de início, data de fim (mês e ano) e a marcação "Suspensão ativa?". As duas datas têm de ficar entre a Data de Início e a Data Limite de Concessão da alocação, e duas suspensões ativas da mesma alocação não podem se sobrepor. O boletim lista as suspensões abaixo da alocação a que pertencem, como "Suspensão ativa" ou "Suspensão inativa", e o Visualizar da alocação mostra cada uma com o período seguido de "Bolsa Suspensa", quando ativa, ou "Bolsa Ativa", quando inativa. Com "Suspensão ativa?" desmarcada, a suspensão fica só como registro do período: ela não entra na conferência de sobreposição e pode cruzar com qualquer outra. Ativa ou não, a suspensão não muda as datas da alocação nem o resultado da busca por bolsas ativas. As suspensões não aparecem na criação da alocação nem no cadastro feito pela tela de matrícula. Na busca avançada, o campo Suspenso encontra as alocações com suspensão num intervalo de meses ("A partir de" e "até"). A opção "Suspensão ativa?" restringe o resultado: "Alguma" fica com as alocações que têm suspensão ativa no intervalo, e "Nenhuma" com as que têm suspensão no intervalo e nenhuma suspensão ativa.

![<edição de uma alocação de bolsa com o subformulário Suspensões, uma ativa e outra inativa>](https://github.com/gems-uff/sapos/blob/main/wiki/bolsa-suspensoes.png)

_Busca Avançada:_ pode-se buscar por número de bolsa, data de início, data limite de concessão, data de encerramento, matrícula, orientador, agência de fomento, tipo de bolsa, nível e por bolsas ativas ou inativas (bolsas inativas são bolsas que cuja alocação já se encerrou -- ou seja, que possuem data de fim preenchida). 

_Emissão de Relatório:_ qualquer busca que seja feita na tela de alocação de bolsas pode ser materializada em um relatório em PDF que contém o número da bolsa, data de início, data limite de concessão, data de encerramento e número da matrícula. Basta usar o botão "Gerar Relatório" após efetuar uma busca.

## ETAPAS ##

**TIPOS DE ETAPAS**

Cada programa de pós-graduação tem suas especificidades. Normalmente, para que o aluno complete o curso, ele precisa cumprir algumas etapas. Cada etapa tem um prazo para ser cumprida. Por exemplo, todo aluno de doutorado precisa defender o Exame de Qualificação em um certo prazo. Pode-se então cadastrar Exame de Qualificação como uma etapa para o nível Doutorado, e especificar o prazo que o aluno tem para cumprir essa etapa (por exemplo, 5 períodos). O prazo pode ser especificado em dias, meses e semestres. O prazo total será a soma dos valores especificados em cada um desses campos. Por exemplo, se para defender o Exame de Qualificação o aluno tiver 5 períodos 2 meses e 1 dia, basta informar 5, 2 e 1 respectivamente nos campos de prazo em períodos, meses e dias dessa etapa. 

Quando o prazo é em períodos, assume-se que o primeiro período começa em março e o segundo período começa em agosto de cada ano. Se a matrícula de um aluno tem data de admissão em Março de 2013 e o sistema diz que ele tem 1 período para realizar a etapa Prova de Inglês, isso significa que ele tem que cumprir essa etapa no máximo até Julho de 2013.  

Por default, o SAPOS já vem com as etapas de Exame de Qualificação, Pedido de Banca e Prova de Inglês cadastradas. É preciso editar essas etapas para cadastrar o prazo que se aplica a cada uma delas no seu programa de pós-graduação. Pode-se excluir algumas dessas etapas, ou cadastrar outras. 

Como o histórico escolar contém um item referente à aprovação no exame de línguas, o cadastro de etapas permite que se indique se uma etapa corresponde a um exame de língua. Basta marcar essa opção para a etapa Prova de Inglês, e no histórico escolar do aluno que já cumpriu essa etapa aparecerá "Exame de Línguas: Aprovado em Prova de Inglês". 

O formulário do tipo de etapa tem Nome, que não se repete, Descrição, Exame de Línguas, Prorrogar com Trancamentos, Ativa? e o subformulário Duração de Etapas. Cada linha da duração tem Nível, Prazo Máximo(períodos), Prazo Máximo(meses) e Prazo Máximo(dias), e os três prazos não podem ser todos zero ("Prazo deve ser de pelo menos um dia"). O prazo de uma matrícula na etapa é o da linha do nível dela, contado a partir da data de admissão, e uma etapa sem linha para o nível não é oferecida às matrículas daquele nível. O SAPOS não deixa remover a linha de um nível quando já existe prorrogação ou etapa realizada por matrícula daquele nível.

Com "Prorrogar com Trancamentos" marcado, cada trancamento da matrícula soma os seus semestres ao prazo da etapa (veja TRANCAMENTOS). No prazo prorrogado de uma prorrogação concedida, entram só os trancamentos que começaram até a data da prorrogação.

"Ativa?" vem marcado. A etapa desativada deixa de ser oferecida em Realizações de Etapas, no subformulário de etapas da matrícula e na escolha da etapa de um tipo de prorrogação, e os tipos de prorrogação dela deixam de ser oferecidos em Prorrogações Concedidas. Ela também sai da busca por etapa atrasada e nunca conta como atrasada. Na matrícula e na página do aluno, a etapa desativada só aparece se a matrícula já a realizou. O prazo dela continua sendo calculado, e a busca por etapa realizada continua oferecendo a etapa.

**TIPOS DE PRORROGAÇÃO**

Em alguns programas de pós-graduação, uma etapa pode ser prorrogada por um determinado período de tempo. Por exemplo, pode ser que o aluno possa pedir prorrogação para cumprir a etapa de Exame de Qualificação. Ao criar um tipo de prorrogação deve-se informar o nome do tipo de prorrogação, a etapa que ela prorroga e por quanto tempo aquela prorrogação adia o prazo que o aluno tem para cumprir aquela etapa. Por exemplo, pode-se criar uma prorrogação chamada "Prorrogação Regular" que prorroga a etapa "Pedido de Banca" por 1 semestre. Aqui, da mesma forma que na tela de etapas, pode-se usar períodos, meses e dias para especificar o prazo que será concedido na prorrogação. 

Pode-se consultar as matrículas que estão com alguma etapa já cumprida na busca avançada de matrículas. Lá também é possível buscar por matrículas que estarão com uma determinada etapa atrasada em uma data específica.   

**PRORROGAÇÕES CONCEDIDAS**

Aqui pode-se cadastrar as prorrogações concedidas. É preciso informar a matrícula, o tipo de prorrogação e a data de concessão da prorrogação. Pode-se também cadastrar essa informação diretamente na tela de matrículas. 

**REALIZAÇÕES DE ETAPAS**

Aqui pode-se cadastrar as etapas realizadas. É preciso informar a matrícula, o tipo de etapa e a data de realização da etapa. Pode-se também cadastrar essa informação diretamente na tela de matrículas. 

## DISCIPLINAS ##

**ÁREAS DE PESQUISA**

Áreas de pesquisa do programa de pós-graduação. Usamos esse cadastro para vincular as disciplinas obrigatórias de área. Cada área tem nome, código, os professores que atuam nela e a marcação "Área de Pesquisa Ativa". Os professores também podem ser ligados às áreas no formulário do professor. Na matrícula, a área aparece como Área de Concentração. Quando a matrícula tem orientador, o SAPOS só aceita a Área de Concentração que for uma das áreas de algum dos orientadores. 

**LINHAS DE PESQUISA**

Cada linha de pesquisa pertence a uma área de pesquisa. Ela tem nome (único), área de pesquisa, os professores da linha e a marcação "Linha de Pesquisa Ativa". Professores e disciplinas também podem ser ligados às linhas nos próprios formulários, e o Visualizar da linha mostra os professores e as disciplinas ligados a ela. A escolha de linhas desses formulários deveria deixar de oferecer linha desativada, ou de área desativada, mas hoje esse filtro não funciona ([issue #722](https://github.com/gems-uff/sapos/issues/722)).

![<lista de linhas de pesquisa com a área e a marcação Linha de Pesquisa Ativa>](https://github.com/gems-uff/sapos/blob/main/wiki/linhas-pesquisa.png)

Na matrícula, o campo Linha de Pesquisa tem de pertencer à Área de Concentração escolhida. Se a matrícula tiver linha e nenhuma área, o SAPOS preenche a área com a da linha. A lista de Área de Concentração oferece só as áreas ativas, e a de Linha de Pesquisa oferece as linhas ativas da área escolhida, ou as linhas ativas de todas as áreas ativas enquanto nenhuma área foi escolhida. Ao trocar a área, a lista de linhas se refaz, e a linha escolhida antes sai da seleção. Na edição de uma matrícula cuja área ou linha foi desativada depois, a lista acrescenta a área ou a linha gravada, que continua selecionada. Essa linha desativada continua na lista mesmo depois da troca de área, e salvar com ela e com outra área é recusado ("Área de Concentração deve ser correspondente à area da linha de pesquisa selecionada").

_Busca Avançada:_ pode-se buscar por nome, área de pesquisa e professor.

**TIPOS DE DISCIPLINAS**

Pode-se criar diversos tipos de disciplinas. Basta dizer o nome do tipo e informar se esse tipo de disciplina tem nota ou não. Por exemplo, a disciplina de Seminários no PCG não tem nota, então criamos um tipo específico para ela. Para exemplificar, listamos outros tipos que podem ser usados: obrigatória de área, obrigatória de curso, optativa, dissertação e tese, entre outros. 

Para os tipos de disciplina, é necessário informar se eles devem aparecer no quadro de horários, e se o nome da turma deve aparecer no quadro de horários. 

**DISCIPLINAS**

Uma disciplina tem um nome, um código, um número de créditos, carga horária, uma ementa e um tipo. Ela também pode ou não pertencer a uma área de pesquisa. 

**TURMAS**

Para criar uma turma é preciso informar o nome da turma (opcional), o ano, semestre e o professor que ministrará a disciplina (por enquanto é possível associar apenas um professor a cada turma). Ao clicar em Editar uma turma existente, é possível adicionar inscrições para aquela turma, ou alterar inscrições existentes.  

_Busca Avançada:_ pode-se buscar por nome, ano, semestre, professor, disciplina e matrículas. A busca por matrícula funciona da seguinte forma: retorna-se todas as turmas em que aquela matrícula está ou já esteve inscrita. 

_Quadro de horários:_ para gerar o quadro de horários de um determinado ano/semestre, basta usar a busca avançada para filtrar pelo ano/semestre desejado, e clicar em "Quadro de Horários". O quadro é gerado em PDF e contém horários e salas de cada disciplina. Para configurar quais disciplinas devem aparecer no quadro de horários, deve-se usar a tela "Tipo de Disciplina".

_Emissão de Pauta:_ pode-se emitir pautas em PDF de turmas. Cada pauta tem o nome da disciplina, os nomes dos inscritos e a situação da inscrição. Se já houver nota lançada, as notas aparecem na pauta. No final há um campo para a assinatura do professor responsável pela turma. 

_Lançamento de Notas:_ pode-se lançar as notas de uma turma usando o link Editar. 

**QUADROS DE HORÁRIOS**

Pode-se criar quadros de horários para determinar os períodos de inscrição e ajustes em disciplinas de cada semestre:

![<tela de criação de quadro de horários>](https://github.com/gems-uff/sapos/blob/main/wiki/criar-quadro-horarios.png)

_Quadro de Horários:_ A tela de quadros de horários possui atalhos para a geraçao do PDF com horários e salas de disciplinas de cada ano/semestre sem o uso da busca descrito em **Turmas**.

A criação de quadros de horários **não** é necessária para o cadastro de outras informações que usam ano/semestre.

**INSCRIÇÕES**

Pode-se lançar inscrições informando a matrícula, turma, situação, nota e se foi reprovado por falta. Isso também pode ser feito na tela de turma ou na tela de matrícula. 

**ALOCAÇÕES**

As alocações informam o horário e sala onde uma determinada turma será ministrada. É possível cadastrar essa informação diretamente na tela de turma. 

**PEDIDOS DE INSCRIÇÃO E PEDIDOS DE INSCRIÇÃO EM DISCIPLINA**

Essas duas telas acompanham a inscrição online em disciplinas. Pedidos de Inscrição lista o pedido que o aluno fez para um semestre, e Pedidos de Inscrição em Disciplina lista cada disciplina pedida, com a situação Solicitada, Válida, Inválida ou Efetivada. Os pedidos nascem da página do aluno, e nenhum papel os cria nem os exclui por essas telas. A validação pelo orientador e a efetivação pela secretaria estão descritas no [Manual de Inscrição Online em Disciplinas](https://github.com/gems-uff/sapos/wiki/Manual-de-Inscrição-Online-em-Disciplinas).

## FORMAÇÃO ##

**CURSOS**

Os cursos são usados para informações estatísticas, pois no cadastro do aluno pode-se informar de qual curso ele veio. No futuro planeja-se disponibilizar buscas complexas que consigam usar essa informação. Por exemplo, pode-se querer saber "Quem são os meus alunos de mestrado que cursaram graduação em Ciência da Computação na UFF"? 

**INSTITUIÇÕES**

Os cursos estão ligados a instituições. O SAPOS já cria diversas instituições por default. Antes de incluir uma, veja se ela já não está cadastrada.  

## LOCALIDADES ##

As informações de localidade são vinculadas ao cadastro do aluno. 

**CIDADES**

Todas as cidades do Brasil já vêm pré-cadastradas no SAPOS. 

**ESTADOS**

Todos os estados do Brasil já vêm pré-cadastrados no SAPOS. 

**PAÍSES** 

Todos os países do mundo já vêm pré-cadastrados no SAPOS. 

## SELEÇÃO ##

O menu Seleção reúne as telas do processo seletivo de candidatos: Editais, Formulários, Consolidações, Comitês, Fases, Configurações de Ranking, Seletor de Ranking e Candidaturas. O processo e cada uma dessas telas estão descritos no [Manual de Seleção de Alunos](https://github.com/gems-uff/sapos/wiki/Manual-de-Seleção-de-Alunos).

Administrador e coordenação usam todas essas telas. A secretaria cadastra editais, comitês e configurações de ranking, usa o Seletor de Ranking, consulta formulários e consolidações e altera candidaturas, mas não acessa a tela de Fases. O professor só vê o menu Seleção quando há candidatura com avaliação atribuída a ele, e então só a tela de Candidaturas, com essas candidaturas. As candidaturas que esperam a avaliação do usuário na fase atual aparecem também na tela de Pendências.

## CONFIGURAÇÕES ##

**PAPÉIS**

O papel determina as permissões que aquele usuário terá no sistema. Por default são criados seis tipos de papéis no SAPOS: administrador, aluno, coordenação, desconhecido, secretaria, professor.  

**USUÁRIOS**

Cada usuário tem um email, um nome e um ou mais papéis. Usuários com papel de administrador têm permissão para usar todas as funções do sistema. A coordenação também pode usar quase todas, exceto as telas de Variáveis e de Configurações de Documentos. A secretaria pode cadastrar e alterar os dados acadêmicos, mas não tem acesso às telas de Usuários, Papéis, Variáveis, Templates de Email e Configurações de Documentos (da aba de configurações, vê apenas o Log), e não cria nem altera consultas, notificações e declarações. Ela pode, porém, criar os usuários de alunos pela tela de matrículas. Usuários com papel de professor podem visualizar os dados acadêmicos, mas em geral não podem editá-los. As exceções são os próprios registros de coordenações de projetos e da avaliação quadrienal, a validação dos pedidos de inscrição em disciplinas dos orientandos e, se a variável professor_login_can_post_grades permitir, o lançamento de notas das próprias turmas. Eles podem usar as buscas avançadas e emitir relatórios e pautas. Emitem também o boletim, quando o tipo de matrícula permite ("Professor pode gerar boletim"), e o histórico de matrícula com defesa aprovada. Professor também não tem permissão de ver a aba de configuração. Usuários com papel de aluno acessam a própria matrícula: a inscrição online em disciplinas (veja o [Manual de Inscrição Online em Disciplinas](https://github.com/gems-uff/sapos/wiki/Manual-de-Inscrição-Online-em-Disciplinas)), o boletim, o histórico depois da defesa aprovada e as declarações que o aluno pode gerar. 

Usuários podem alterar Email e Senha na página "Editar perfil", localizada no menu "Principal". O email do usuário, novo ou alterado, tem de ser um endereço válido.

**Entrada no sistema.** O campo "Email ou CPF" da tela de login aceita o email do usuário ou o CPF do professor ou do aluno ligado a ele, com ou sem pontuação. CPF cadastrado sem nenhuma letra ou dígito (só traço ou ponto, por exemplo) não serve de login. Quando a entrada falha, a mensagem é sempre "E-mail, CPF ou senha inválidos.", sem dizer se a conta existe.

Depois de 10 tentativas erradas seguidas, a conta fica bloqueada, e o SAPOS manda ao usuário um email com o link de desbloqueio. Enquanto ela estiver bloqueada, nem a senha certa entra. A conta volta a entrar pelo link desse email (que pode ser pedido de novo em "Não recebeu instruções de desbloqueio?"), pela troca de senha em "Esqueceu a senha?", ou sozinha depois de 1 hora. O administrador também desbloqueia a conta ao gravar uma senha nova para o usuário na tela de Usuários. Quem tinha marcado "Lembrar de mim" e teve a conta bloqueada vê "Sua conta está bloqueada." ao abrir o SAPOS.

Os formulários "Esqueceu a senha?", "Não recebeu informações de confirmação?" e "Não recebeu instruções de desbloqueio?" dão sempre a mesma resposta, exista ou não conta com o email informado; o email só sai quando há conta.

**LOG**

A tela de log registra ações realizadas por usuários nos dados do sistema. Cada inclusão, alteração e exclusão é registrada, caso haja necessidade de auditoria ou de desfazer uma operação indesejada. O sistema de log guarda o valor antigo do dado, caso necessário. 

**TEMPLATES DE EMAIL**

A tela de templates de email pode ser usada para configurar emails enviados pelo SAPOS. Se nenhuma configuração for adicionada, o SAPOS usará emails padrões pré-configurados. Entretanto, é possível adicionar templates próprios clicando em "Adicionar" e selecionando uma das opções de template. Ao selecionar uma opção, o sistema preenche os campos com os emails pré-configurados e permite a alteração.

![<tela de adição de templates>](https://github.com/gems-uff/sapos/blob/main/wiki/email-template.png)

A lista completa de templates aparece nas opções da tela ao clicar em "Adicionar". Entre eles, estão os usados nas seguintes situações:

- Criar etapa: accomplishments:email_to_student, accomplishments:email_to_advisor
- Criar orientação: advisements:email_to_advisor
- Editar inscrição: class_enrollments:email_to_professor, class_enrollments:email_to_student, class_enrollments:email_to_advisor
- Editar matrícula: class_enrollments:email_to_professor
- Editar turma: course_classes:email_to_professor
- Criar prorrogação: deferrals:email_to_student, deferrals:email_to_advisor
- Criar usuário: devise:confirmation_instructions
- Criar matrícula para estudante: devise:invitation_instructions
- Pedir para resetar senha: devise:reset_password_instructions
- Pedir para desbloquear conta: devise:unlock_instructions
- Alterar email ou senha da conta: devise:email_changed, devise:password_change
- Inscrição online em disciplinas: student_enrollments:email_to_student, student_enrollments:email_to_advisor, student_enrollments:removal_email_to_student, student_enrollments:removal_email_to_advisor, enrollment_requests:email_to_student, class_enrollment_requests:email_to_student, class_enrollment_requests:removal_email_to_student
- Processo seletivo: admissions/admissions:send_token (código de identificação da inscrição), admissions/admissions:recover_tokens (recuperação do código), admissions/apply:email_to_student (inscrição realizada), admissions/apply:edit_email_to_student (inscrição alterada), admissions/apply:confirm_email_change (confirmação do novo email da inscrição, enviada ao endereço novo), admissions/apply:request_letter (carta de recomendação solicitada)


**VARIÁVEIS**

A tela de variáveis pode ser usada para determinar comportamento específico para algumas funções do SAPOS. Atualmente, as variáveis que podem ser configuradas nessa tela são as seguintes: 

* multiple_advisor_points: indica quantos pontos um orientador deve somar para cada orientação que faz em conjunto com outro professor credenciado
* single_advisor_points: indica quantos pontos um orientador deve somar para cada orientação que faz sozinho ou em conjunto com outro professor não credenciado 
* identity_issuing_country: indica o país default de emissão da carteira de identidade dos alunos. Sempre que esse campo do cadastro de alunos for nulo, esse valor será usado
* class_schedule_text: é um texto que aparece no final do quadro de horários. Como um exemplo, no PGC/UFF usamos "Alunos interessados em cursar disciplinas de Tópicos Avançados devem consultar os respectivos professores antes da matrícula."
* notification_footer: texto que aparece no rodapé dos emails de notificação enviados pelo SAPOS. 
* redirect_email: endereço de email para onde as notificações devem ser enviadas, caso não se deseje que elas sejam enviadas para os destinatários originais. Se o valor dessa variável estiver em branco, nenhuma notificação será enviada. Veja explicação específica sobre isso na seção de notificações deste manual. 
* reply_to: endereço de email para onde vão as respostas dos emails automáticos.
* minimum_grade_for_approval: nota mínima para aprovação (6,0 se a variável não existir).
* grade_of_disapproval_for_absence: nota atribuída na reprovação por falta. Tem de ser menor que a nota mínima para aprovação.
* professor_login_can_post_grades: indica se o professor, com o próprio usuário, pode lançar notas das suas turmas. O valor yes habilita turmas do semestre atual, yes_all_semesters habilita qualquer semestre, e qualquer outro valor não habilita.
* quadrennial_period: período da avaliação quadrienal, usado nos registros da tela Avaliação quadrienal - 4N.
* instance_name: nome da instalação, exibido no cabeçalho das páginas e na tela de login.
* enable_advisor_accreditation_validation: ativa a validação de credenciamento de orientadores no nível da matrícula (yes/no).
* month_year_range, year_semester_range, past_calendar_range e academic_calendar_range: quantos anos para trás e para a frente os campos de mês/ano, de ano/semestre e os calendários oferecem, no formato `anos_para_trás:anos_para_a_frente` (por exemplo, `20:10`).
* max_upload_size_mb: tamanho máximo, em MB, de cada arquivo enviado nos formulários do processo seletivo (inscrição, cartas de recomendação, formulários de fase e rankings), um número inteiro de 1 a 15. Em branco, ou sem a variável, vale 15. Serve para baixar o limite: acima de 15 o valor é recusado. Arquivo já gravado não é conferido de novo quando o limite baixa. A foto do aluno e a imagem das configurações de documento têm limite fixo de 15 MB.

Cada variável existe uma vez só: o SAPOS recusa criar uma segunda linha com o mesmo nome, ou trocar o nome de uma linha para o de outra que já existe ("a variável ... já existe e não pode ser duplicada"). Se o banco já tem duas linhas com o mesmo nome, vindas de antes dessa regra, o SAPOS também recusa editar qualquer uma delas ("a variável ... está repetida em outra linha; exclua a linha repetida antes de editar esta"); depois de excluir uma, a outra volta a ser editável.

As variáveis multiple_advisor_points e single_advisor_points influenciam no cálculo da coluna Pontos de Orientação na tela de Professor.   

O nível do programa na CAPES, impresso no histórico dos alunos, deixou de ser uma variável. Ele é cadastrado, com o período de vigência, na tela Configurações > Conceito CAPES.

**CONCEITO CAPES**

Registra o conceito do programa na CAPES ao longo do tempo. Cada registro tem Nível (o conceito), Portaria (opcional), Data de início e Data de fim. A Data de fim fica em branco enquanto o conceito estiver em vigor. Dois registros não podem ter períodos sobrepostos ("Já existe um conceito CAPES que se sobrepõe a este período"), mas o conceito seguinte pode começar na mesma data em que o anterior termina, porque o dia da Data de fim já não pertence ao registro.

Os documentos da matrícula usam o conceito em vigor na data de defesa. O histórico imprime o nível no campo CONCEITO CAPES, e o histórico e o boletim imprimem a portaria, entre parênteses, ao lado do nome do curso. Na busca, o campo "Ativo?" separa os registros em vigor hoje dos demais. A tela é acessível a administrador e coordenação.

![<lista de conceitos CAPES com nível, portaria e período de vigência>](https://github.com/gems-uff/sapos/blob/main/wiki/conceito-capes.png)

## INFORMATIVOS ##

**CONSULTAS** 

Essa tela é acessível a administrador, coordenação e secretaria. A secretaria pode executar as consultas, mas não criá-las, alterá-las nem excluí-las. Ela permite criar consultas complexas em SQL, que depois podem ser usadas para envio de notificações. As consultas podem ser executadas clicando-se no ícone de grade que aparece ao lado do nome da consulta. Um exemplo de consulta é mostrado na próxima seção (NOTIFICAÇÕES). 

**NOTIFICAÇÕES**

Notificações são mensagens de email automáticas enviadas pelo SAPOS. Algumas são automáticas: 

* Envio de email a cada vez que uma nota é alterada ou lançada no sistema. São notificados o aluno, o orientador do aluno e o professor da disciplina. 
* Envio de email a cada vez que uma etapa é concluída. São notificados o aluno e o orientador. 
* Envio de email a cada vez que uma prorrogação é aprovada. São notificados o aluno e o orientador. 

É possível também criar notificações específicas usando as consultas SQL criadas na tela anterior. Essas notificações podem ser enviadas em situações onde deseja-se avisar o aluno de algum prazo ou exigência. As notificações têm uma periodicidade. Elas podem ser enviadas diariamente, semanalmente, mensalmente, semestralmente ou anualmente. Com a frequência Manual, só são enviadas quando alguém usa a ação "Enviar agora". Se alguma mensagem não puder ser enviada -- falha no envio, ou linha da consulta cujo destinatário saiu vazio, como um aluno sem email --, a ação diz quantas, em vez de "Notificação disparada com sucesso"; o motivo fica no log do servidor. Com o envio de emails desligado (variável `redirect_email` vazia), a ação diz que a notificação não foi disparada. É possível também definir o offset do envio, que se soma ao início de cada período: o dia 1º do mês na frequência mensal, 1º de março e 1º de agosto na semestral, 1º de janeiro na anual, a segunda-feira na semanal e a meia-noite na diária. Por exemplo, uma notificação mensal com offset 0 é enviada no dia 1º, e com offset 5 é enviada no dia 6 de cada mês (1º + 5 dias). Uma semanal com offset 2 sai na quarta-feira. Número sem unidade conta dias. Também valem `y` (anos), `M` (meses), `w` (semanas), `d` (dias), `h` (horas), `m` (minutos) e `s` (segundos), como em `1w` ou `5d12h`. O offset pode ser negativo, e então antecipa o envio. Uma mensal com offset -2 sai no penúltimo dia do mês anterior. Ele não pode alcançar a duração do período, por isso a diária só aceita horas e minutos. O envio sai na primeira execução da rotina diária de manutenção do servidor depois do instante calculado. Quando o offset tem horas, o dia do envio depende do horário em que essa rotina roda. Pode-se também definir o deslocamento da data da consulta. Esse deslocamento atua em cima da variável data_consulta que tem que ser adicionada em consultas que serão usadas em notificações. Ela vale o início do período mais o offset da consulta, qualquer que seja o offset da notificação. Abaixo colocamos um exemplo para facilitar o entendimento. 

Na tela de CONSULTAS, criar uma consulta SQL da seguinte forma: 

```
SELECT students.email AS email, 
	students.name AS name, 
	due_date AS due_date
FROM phase_completions 
	INNER JOIN enrollments ON enrollments.id = phase_completions.enrollment_id 
	INNER JOIN students ON students.id = enrollments.student_id
WHERE completion_date <= :data_consulta
AND enrollments.id NOT IN (SELECT dismissals.enrollment_id from dismissals)
AND phase_completions.phase_id = 1
AND enrollments.enrollment_status_id = 2
```

Note o uso da variável :data_consulta. Essa consulta retorna todos os alunos que já completaram a etapa Pedido de Banca, mas que ainda não foram desligados. Pelas regras do PGC, todo aluno, após pedir banca, tem prazo de 45 dias para defender. Ao defender, é desligado (motivo = Titulação) imediatamente. Essa consulta serve então para alertar a coordenação caso algum aluno tenha pedido banca mas não tenha defendido no prazo. Para que isso funcione a contento, na tela CONSULTAS, deve-se configurar o parâmetro data_consulta como sendo do tipo DATE. Deve-se também dar um nome para essa consulta. No nosso caso, demos o nome de "Alunos ainda não desligados". 

Na tela de NOTIFICAÇÕES, demos um título para a notificação "COORD: Alunos ainda não desligados". Escolhemos frequência mensal, Offset da notificação = 17, Offset da consulta = -2M. Esse offset é de 2 meses. Isso significa que, ao fazer a consulta, a variável :data_consulta será o dia 1º do mês decrescido de 2 meses. Isso faz com que o sistema busque os alunos que pediram banca até o dia 1º de dois meses atrás. Além disso, o offset da notificação diz que a mensagem de notificação será enviada sempre no dia 18 de cada mês (1º + 17 dias). Assim, o envio de 18 de maio consulta com :data_consulta igual a 1º de março. 

Para completar o cadastro, é preciso também configurar os templates, escritos na linguagem Liquid (campo "Formato do Template"). Templates no formato ERB, de versões anteriores, não podem mais ser criados nem alterados. Para mudar um deles, converta-o para Liquid e troque o formato. Primeiro, o template do destinatário. No nosso caso, estamos enviando para dois destinatários:

```
{% emails Coordenação %}; secretaria.pos@ic.uff.br 
```

A tag `emails` seleciona os emails dos usuários que têm o papel Coordenação no sistema, separados por ponto e vírgula, e a eles se soma o email secretaria.pos@ic.uff.br. 

Por último, é necessário preencher o template do assunto do email (no nosso caso será "Alunos ainda não desligados"), e o template do corpo do email, que é mostrado abaixo.

```
Prezado Coordenador, 

Informamos que os seguintes alunos pediram banca há mais de 45 dias, mas ainda não foram desligados no SAPOS:

{% for record in records %}
 - {{ record.name }} ({{ record.email }})
{% endfor %}
```

Em instalações novas, essa notificação já vem cadastrada, com frequência Manual, junto com uma versão mais completa da consulta e outros exemplos.

Nesse caso, escolhemos a opção de enviar um email único contendo a lista com todos os nomes de alunos que foram retornados pela consulta. Pode-se também enviar um email individual para cada resultado. Por exemplo, para notificar o aluno de que o prazo dele para pedido de banca termina dentro de X tempo. 

A monografia de projeto final de João Felipe e Luis Vieira detalha melhor o uso de notificações. Quando ela foi produzida, ainda não havia a separação de consultas e notificações (tudo era cadastrado na mesma tela, a de notificações).  

Para impedir o envio de notificações, basta criar a variável redirect_email na tela de variáveis, e deixá-la sem valor nenhum. Vazia, ela também impede os emails de conta de usuário, como convites e troca de senha. Em instalações novas, a variável já vem criada e vazia, e é preciso excluí-la (ou preenchê-la) para que o SAPOS envie emails. Pode-se também colocar um endereço de email como valor dessa variável. Nesse caso, as notificações são todas enviadas para esse email de redirecionamento, independente de quem seria o destinatário original. Para que as notificações sejam enviadas para o destinatário original, a variável redirect_email não deve existir.

**NOTIFICAÇÕES ENVIADAS**

Essa tela lista os emails que o SAPOS enviou, do mais recente para o mais antigo, com as colunas Notificação, Para, Assunto, Corpo e Data de Execução. O Visualizar de cada email mostra também os nomes dos Anexos. Entram na lista as mensagens das notificações cadastradas e as automáticas: de notas, etapas, prorrogações, orientações, inscrição online em disciplinas e processo seletivo. Na coluna Notificação, a mensagem de uma notificação cadastrada traz o título dela, com link. As automáticas, e as de notificação que já foi excluída, trazem "Notificação Síncrona ou Assíncrona Removida".

![<lista de notificações enviadas, com as automáticas e uma de notificação cadastrada, com link>](https://github.com/gems-uff/sapos/blob/main/wiki/notificacoes-enviadas.png)

Os emails de conta de usuário (convite, confirmação, troca e recuperação de senha, desbloqueio) não passam por essa lista. Quando a variável redirect_email está vazia, o SAPOS não envia nada e também não registra nada aqui. Quando ela desvia uma mensagem para o endereço de redirecionamento, a coluna Para mostra esse endereço, e o corpo começa com "Originalmente para", seguido dos destinatários originais.

A tela é só de consulta, sem criação, alteração ou exclusão, e é acessível a administrador, coordenação e secretaria.

**DECLARAÇÕES**

Uma declaração é um documento em PDF cujo texto sai de um template preenchido com o resultado de uma consulta da tela CONSULTAS. Ao cadastrar uma declaração, informa-se:

* Nome da Declaração.
* Pode ser gerada pelo aluno: com essa opção marcada, a declaração passa a ser oferecida ao aluno na página da matrícula e ao professor no Visualizar da matrícula. Ela só pode ser marcada se a consulta tiver um único parâmetro, chamado matricula_aluno.
* Consulta: a consulta cujo resultado alimenta o texto.
* Formato do Template e Template do Corpo: o texto da declaração, em Liquid. Ao lado do campo, o formulário lista as variáveis, filtros e tags disponíveis. As colunas da consulta cujo valor é o mesmo em todas as linhas do resultado podem ser escritas no texto pelo nome, como `{{ nome_da_coluna }}`, e `records` percorre todas as linhas. Como nas notificações, templates ERB não podem mais ser criados nem alterados.
* Validade (meses): quantos meses a declaração vale a partir da emissão. Só tem efeito quando o documento é assinado por Código QR (veja CONFIGURAÇÕES DE DOCUMENTOS), e nesse caso o rodapé informa "Documento válido até" e a data. Em branco, a declaração não expira. Numa declaração nova, o campo vem preenchido com a validade da configuração de documentos usada em declarações.

Há três caminhos para gerar o PDF. Na tela de declarações, o ícone Simular de cada declaração abre os parâmetros da consulta. Preenchidos os valores e clicado Simular, o SAPOS mostra o resultado da consulta, uma pré-visualização do texto e, quando a consulta retorna alguma linha, um ícone que gera o PDF. No Visualizar de uma matrícula, o bloco Declarações reúne o boletim, o histórico e as declarações marcadas como "Pode ser gerada pelo aluno", já com o número daquela matrícula. Administrador, coordenação e secretaria escolhem ali, para cada documento, entre gerar sem assinatura ("Sem ass."), com assinatura manual ("Ass. manual") ou com assinatura por QR code ("Ass. QR Code"). Os demais usuários veem só "Gerar", e o documento sai com o tipo de assinatura da configuração de documentos. O aluno encontra o mesmo bloco na página da própria matrícula (veja PÁGINA INICIAL). Se a consulta não retornar nada para a matrícula, o SAPOS avisa que não há dados para gerar a declaração e orienta o aluno a procurar a secretaria.

![<bloco Declarações no Visualizar de uma matrícula, com as colunas Sem ass., Ass. manual e Ass. QR Code>](https://github.com/gems-uff/sapos/blob/main/wiki/declaracoes-matricula.png)

![<topo e rodapé de uma declaração assinada por QR code, com o código, o endereço do documento e a validade>](https://github.com/gems-uff/sapos/blob/main/wiki/declaracao-qrcode.png)

Quem não é administrador, coordenação ou secretaria recebe o boletim, o histórico e as declarações com a marca d'água "DOCUMENTO PARA USO INTERNO E SEM VALOR OFICIAL", exceto quando o documento é assinado por Código QR.

Administrador e coordenação cadastram, alteram e excluem declarações. A secretaria simula e gera, mas não cria, altera nem exclui.

**DOCUMENTOS ASSINADOS**

Todo PDF gerado com assinatura por Código QR fica registrado nessa tela, seja histórico, boletim, declaração, quadro de horários ou relatório. O QR code e o endereço impressos no rodapé do documento abrem o arquivo guardado pelo SAPOS, sem pedir login, para que qualquer pessoa confira o original.

A lista mostra Gerado por, Nome do Arquivo, Identificador (o código que aparece no endereço do documento), Data de Criação e Data de Expiração, que traz "Invalidado" no lugar da data quando o documento foi invalidado. Cada documento tem ações para baixar o arquivo e para invalidá-lo. Invalidado ou expirado, o documento deixa de abrir pelo QR code, que passa a mostrar "Documento invalidado ou expirado". No próprio dia da Data de Expiração, o documento ainda abre. Os registros não podem ser excluídos. A edição muda apenas a Data de Expiração, e o texto de validade já impresso no documento continua o mesmo.

![<lista de documentos assinados, com um documento invalidado e as ações de baixar e invalidar>](https://github.com/gems-uff/sapos/blob/main/wiki/documentos-assinados.png)

A ação "Gerar Documento Assinado" cria um documento avulso, assinado por Código QR, a partir de quatro campos: Nome do Arquivo (o SAPOS acrescenta ".pdf" se faltar), Título do Documento (vem preenchido com "DECLARAÇÃO"), Corpo do Documento e Validade (meses). A Validade vem preenchida com a da configuração de documentos usada em declarações, e em branco o documento não expira. O documento usa o cabeçalho dessa mesma configuração.

A tela é acessível a administrador, coordenação e secretaria.

**CONFIGURAÇÕES DE DOCUMENTOS**

Essa tela, acessível só ao administrador, define o cabeçalho e o tipo de assinatura dos PDFs que o SAPOS gera. Cada configuração tem:

* Nome.
* Logo, Escala, X e Y: a imagem que aparece à direita do cabeçalho, o tamanho dela e a posição dentro do quadro. Sem logo, o SAPOS usa a imagem que vem com o sistema.
* Header: o texto do cabeçalho, à esquerda do logo.
* Tipo de Assinatura: "Sem Assinatura" imprime no rodapé apenas a data e a hora da geração; "Manual" imprime o local e a data, um aviso sobre a validade do documento e uma linha para a assinatura do coordenador; "Código QR" imprime o QR code, a data e a hora da assinatura e o endereço do documento, e registra o documento em DOCUMENTOS ASSINADOS.
* Validade (meses): só pode ser preenchida com o tipo de assinatura Código QR. Em branco, os documentos não expiram.
* Usar em relatórios, Usar no histórico, Usar no boletim, Usar no quadro de horários e Usar em declarações: os documentos a que a configuração se aplica. "Relatórios" são os PDFs gerados pelo botão "Gerar Relatório" das buscas, as pautas de turma e os relatórios de editais de seleção. Os documentos avulsos de DOCUMENTOS ASSINADOS seguem a configuração de declarações.
* Prioridade: quando mais de uma configuração está marcada para o mesmo documento, vale a de maior prioridade.

O botão Visualizar do formulário gera um PDF de amostra com os valores que estão na tela, antes de salvar. Na lista, o ícone de cópia duplica uma configuração existente.

![<formulário de uma configuração de documentos com logo, cabeçalho, assinatura por Código QR e validade, usada em declarações>](https://github.com/gems-uff/sapos/blob/main/wiki/configuracoes-documentos.png)

## BUGS CONHECIDOS ##

Existe um bug conhecido, relacionado ao subform do active_scaffold. Ele se manifesta escondendo campos relacionados a outras tabelas. Por exemplo, na tela de matrícula, o campo nome da turma que relaciona aquela matrícula com as disciplinas que já cursou às vezes desaparece da tela. Para contornar esse tipo de problema, normalmente basta entrar na tela de disciplinas/inscrições, e voltar à tela de matrícula. Os campos aparecem novamente, e pode-se continuar usando o sistema sem problemas. Esse bug está em nossa lista de prioridades a serem resolvidas.