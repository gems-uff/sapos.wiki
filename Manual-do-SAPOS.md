**(This page is in Portuguese because it is intended for SAPOS final users)**

O SAPOS possui diversas funcionalidades, as quais listamos a seguir. As funcionalidades estão agrupadas por afinidade em diversas abas. Abaixo, agrupamos as funcionalidades da mesma forma em que elas aparecem no SAPOS. Para cada tipo de informação mantida pelo SAPOS existe uma opção de busca simples. Em algumas telas mais importantes, existe a opção de busca avançada que é capaz de cruzar diversas informações. Sempre que essa opção existir para alguma tela, ela estará explicitada abaixo. 

## ALUNOS ##

**ALUNOS**

Existe uma separação entre os conceitos de aluno e matrícula. O aluno contém as informações pessoais do aluno (como nome, filiação, endereço, formação passada, etc.). Um aluno pode ter diversas matrículas ao longo do tempo. 

**MATRÍCULAS**

Uma matrícula associa um aluno a uma matrícula no curso. As principais informações são a data de admissão, nível, tipo de matrícula. Diversas outras informações relacionam-se com a matrícula, como por exemplo: quais são as bolsas que esse aluno já teve, quem é o professor que o orienta, quais as disciplinas que ele já cursou, quais as etapas que ele já concluiu, quais prorrogações ele pediu e se ele já foi desligado do curso ou continua ativo. 

_Busca Avançada:_ a busca avançada de matrícula é apresentada abaixo. Cabe ressaltar a possibilidade de buscar por etapas atrasadas em uma determinada data. Por exemplo, eu poderia querer saber quais alunos precisam pedir banca até Julho de 2013. Para isso, basta eu consultar por etapa atrasada "pedido de banca" em Agosto de 2013 (note que os nomes das etapas são configuráveis).

![<tela de busca avançada de matrícula>](http://www.ic.uff.br/~vanessa/images/sapos/busca-matricula.png)

_Emissão de Histórico:_ o histórico escolar do aluno contém as disciplinas cursadas com aproveitamento pelo aluno. É o documento que normalmente é entregue ao aluno quando ele conclui o curso. 

_Emissão de Boletim:_ o boletim contém as disciplinas cursadas pelo aluno, com informações adicionais como total de créditos por período e CR por período. Ele contém as reprovações e disciplinas incompletas (ou seja, que estão sendo cursadas atualmente). 

_Inscrição em Disciplinas:_ a secretaria pode usar a tela de matrículas para realizar a inscrição em disciplinas daquele aluno. Isso é útil pois é possível cadastrar todas as inscrições em disciplinas de um mesmo aluno de uma única vez.  

_Emissão de Relatório:_ qualquer busca que seja feita na tela de matrículas pode ser materializada em um relatório em PDF que contém o número da matrícula, nome do aluno, data de admissão e data de desligamento. Basta usar o botão "Gerar Relatório" após efetuar uma busca. 

**NÍVEIS**

Um nível é basicamente um tipo de curso. Por default, o SAPOS já cria os níveis graduação, especialização, mestrado e doutorado. No entanto, os nomes dos níveis são configuráveis (basta excluir estes e adicionar outros). Uma matrícula sempre está associada a um nível. 

**RAZÕES DE DESLIGAMENTO** 

Uma matrícula, após certo tempo, terá um desligamento associado. Isso ocorre quando o aluno termina o curso ou quando desiste do curso, por exemplo. As razões de desligamento são configuráveis. Por default, o SAPOS já cria as seguintes razões de desligamento: Defesa, Rendimento, Desistência, Prazo, Especial => Regular. Outras podem ser adicionadas, conforme a necessidade do programa de pós-graduação. 

**TIPOS DE MATRÍCULA**

Uma matrícula está associada a um tipo de matrícula. O SAPOS, por default, já cria os seguintes tipos de matrícula: Avulso, Especial, Regular.

## PROFESSORES ##

**PROFESSORES**

O SAPOS permite cadastrar professores que atuam como orientadores dos alunos, mesmo que eles não sejam credenciados no programa de pós-graduação. Para controlar os professores que estão credenciados, existe a funcionalidade de credenciamento. 

_Cálculo de Pontos de Orientação:_ No link "Visualizar" dessa tela, é possível obter a lista das orientações ativas de cada professor. Ao lado de cada matrícula que está sendo orientada por aquele professor aparece um valor que pode ser 0,5 ou 1,0. Trata-se dos pontos de orientação. Sempre que houver um co-orientador credenciado para aquela matrícula, é atribuído 0,5 pontos de orientação para cada orientador. Sempre que não houver co-orientador, ou que o co-orientador não seja credenciado em nenhum nível, é atribuído 1,0 ponto de orientação para o orientador credenciado. A figura abaixo mostra um exemplo. 

![<tela de pontos de orientação>](http://www.ic.uff.br/~vanessa/images/sapos/pontos-orientacao.png)  

**ORIENTAÇÕES**

É possível cadastrar orientações na tela de orientação informando o nome do orientador, o número da matrícula e se aquele é o orientador principal daquela matrícula. Note que matrículas que possuem mais de um orientador podem ser cadastradas mais de uma vez nessa tela. Para facilitar, existe um atalho para essa funcionalidade na tela de matrícula. Lá é possível adicionar todos os orientadores de uma determinada matrícula de uma vez só.   

_Busca Avançada:_ a busca avançada de orientações permite cruzar informações como o nome do orientador, se a orientação está ativa ou não (entende-se por orientação ativa toda aquela em que não existe um desligamento associado à matrícula do orientando), nome do aluno, entre outros. 

**CREDENCIAMENTOS**

Para separar os professores que são credenciados dos que não são, deve-se cadastrar a informação de credenciamento. Para adicionar um credenciamento informa-se o nome do professor, o nível em que ele está credenciado. Como exemplo, um professor pode estar credenciado para orientar apenas mestrado, e outro pode estar credenciado para orientar mestrado e doutorado. Nesse último caso, adiciona-se a informação de credenciamento duas vezes: uma para mestrado, e outra para doutorado. Quando um professor é descredenciado, basta excluir a informação de credenciamento dele. As orientações antigas dele continuam preservadas, uma vez que ele continua existindo como professor -- apenas o credenciamento é apagado. 

##BOLSAS##

**AGÊNCIAS DE FOMENTO**

Agências de fomento que fornecem bolsas aos alunos do programa. O SAPOS já cria algumas por default. 

**TIPOS DE BOLSA**

Cada agência de fomento tem alguns tipos de bolsa com especificidades. Esse tipos podem ser cadastrados nessa tela. O SAPOS já cadastra alguns tipos por default, como por exemplo "DS" para bolsas da agência de fomento "CAPES". 

**BOLSAS**

Aqui devem ser incluídas todas as bolsas de que o Programa de Pós-Graduação dispõe para alocar para seus alunos. Cada bolsa deve receber um número (por exemplo "CAPESMDS01") que será usado para fazer referência a essa bolsa. Uma bolsa tem uma data de início (que é quando ela foi concedida pela agência de fomento ao programa) e uma data de fim. A data de fim deve ficar em branco se a bolsa foi concedida sem prazo específico para o programa, ou seja, se ela puder ser alocada a várias alunos ao longo de sua vida útil.  

**ALOCAÇÃO DE BOLSAS**

Normalmente, uma bolsa pode ser alocada a diversos alunos ao longo de sua vida útil. Ao criar uma alocação de bolsa, deve-se informar o número de matrícula, o número da bolsa, a data de início e a data limite de concessão da bolsa. Quando a bolsa terminar (ou se o aluno desistir da bolsa), deve-se editar essa alocação de bolsa e adicionar a data de fim da bolsa. O SAPOS faz algumas validações importantes. A Figura abaixo mostra duas alocações, em momentos diferentes, para uma mesma bolsa. O SAPOS permite isso.

![<alocação ok>](http://www.ic.uff.br/~vanessa/images/sapos/alocacao-ok.png)

Caso alguém tente fazer alocações sobrepostas da mesma bolsa, o SAPOS emite mensagem de erro e não permite o cadastro. A Figura abaixo mostra um exemplo. 

![<alocação com erro>](http://www.ic.uff.br/~vanessa/images/sapos/alocacao-errada1.png)

Outra fonte de erro acontece ao tentar alocar uma bolsa que ultrapassa a data de início ou de fim cadastrada para aquela bolsa. A Figura abaixo mostra dois exemplos de alocações inválidas. 

![<alocação com erro>](http://www.ic.uff.br/~vanessa/images/sapos/alocacao-errada2.png)

É possível também fazer o cadastro de alocação de bolsa diretamente na tela de matrícula. Ali, as mesmas verificações são realizadas. 

##ETAPAS##

**PRORROGAÇÕES CONCEDIDAS**

**REALIZAÇÕES DE ETAPAS**

**TIPOS DE ETAPAS**

**TIPOS DE PRORROGAÇÃO**

##DISCIPLINAS##

**ÁREAS DE PESQUISA**

**DISCIPLINAS**

**TIPOS DE DISCIPLINAS**

**TURMAS**

_Busca Avançada:_

_Emissão de Pauta:_

**INSCRIÇÕES**

**ALOCAÇÕES**

##FORMAÇÃO##

**CURSOS**

**INSTITUIÇÕES**

##LOCALIDADES##

**CIDADES**

**ESTADOS**

**PAíSES** 

##CONFIGURAÇÕES##

**USUÁRIOS**

**PAPÉIS**