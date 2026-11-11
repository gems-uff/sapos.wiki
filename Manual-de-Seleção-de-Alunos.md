**(This page is in Portuguese because it is intended for SAPOS final users)**

(Em construção)

Este manual descreve o processo de seleção de alunos para ingresso no programa pelo SAPOS. Atualmente, ele é composto por seis partes:

- [Descrição resumida do processo](#descrição-resumida-do-processo)
- Criação de formulários
- Criação de edital de seleção
- Uso por candidatos
- Uso por quem deve enviar carta de recomendação (opcional)
- Relatórios de inscrições

# Descrição resumida do processo

O processo de seleção em um determinado período ocorre da seguinte forma:

1. A coordenação cadastra formulários de seleção e de carta de recomendação (caso se aplique)

2. A coordenação ou secretaria cadastra editais de seleções para cada processo seletivo (e.g., mestrado, doutorado), indicando os formulários usados e as datas.

3. Durante o período indicado no edital, candidatos preenchem o formulário. O código de identificação da inscrição, que permite alterá-la ou visualizá-la, é enviado só por email, para o endereço da inscrição, e a tela não o exibe. Em edital com "Fluxo com sessão", o candidato informa nome e email, recebe o código e o digita para abrir o formulário. Nos demais, recebe o código e o link ao enviar o formulário. Quem perder o código pode pedi-lo de novo pela opção "Esqueci meu código de identificação", que o reenvia ao email da inscrição. Se o SAPOS não estiver enviando emails, o candidato é orientado a procurar a secretaria do programa. O email da inscrição tem de ser um endereço válido. Quando o candidato altera o email no formulário, a troca só vale depois de confirmada por um link que o SAPOS envia ao endereço novo, válido por dois dias. Até a confirmação, continuam valendo o email e o código de identificação anteriores, e a tela da inscrição oferece a opção "Desistir da troca de e-mail". Confirmada a troca, o código é renovado e enviado ao endereço novo.

4. Se o edital cadastrado considerar carta de recomendação, indicados pelos candidatos recebem email diretamente do SAPOS com link único para o preenchimento

5. A coordenação ou secretaria pode baixar relatórios em PDF ou XLSX com as inscrições dos candidatos, ou visualizar a lista no edital de seleção. Nas telas internas, o código de identificação inteiro aparece só para quem gerencia o processo seletivo (administrador, coordenação e secretaria). Os demais, como os membros das comissões, veem apenas o identificador da inscrição, formado pelos seis primeiros caracteres do código.

# Criação de formulários

A criação de formulários pode ser feita pela coordenação utilizando a página "Formulários" no menu "Seleção":

![image](https://github.com/gems-uff/sapos/assets/327789/0a801829-31b3-44fc-9b72-d0d909cc2549)

O formulário deve ter nome, tipo e campos customizados. Existem dois tipos de formulário atualmente: "Formulário" se refere ao formulário preenchido pelo candidato para a seleção e "Carta de Recomendação" se refere ao formulário preenchido pelo indicado a enviar carta de recomendação. 

![image](https://github.com/gems-uff/sapos/assets/327789/92c457e7-b2a6-4dff-a143-8bd9b1549e25)

Para adicionar campos no formulário, a opção "Adicionar campo" pode ser usada. Ela exibe um sub-formulário com as seguintes colunas:

- Ordem: permite reordenar campos do formulário usando as setas
- Campo: nome do campo que aparece no formulário
- Descrição: descrição adicional para o campo (também aparece no formulário)
- Tipo: formato do campo
- Sincronizar: permite sincronizar campo do formulário com algum atributo de Candidatura/Indicação
- Configuração: permite configurar outras carecterísticas do campo. Por exemplo, obrigatoriedade do preenchimento, ou itens disponíveis em uma seleção.

![image](https://github.com/gems-uff/sapos/assets/327789/c49c4844-bb5e-44ce-b6ac-7d3afb3aedcf)

A figura abaixo exibe a configuração de um campo de texto* obrigatório com sincronização de Nome:

![image](https://github.com/gems-uff/sapos/assets/327789/ba0f84e4-8d41-46f7-bcbf-01e4453bda09)

O resultado visual deste campo é:

![image](https://github.com/gems-uff/sapos/assets/327789/3539b461-d462-471d-ba80-daf0d1b185c0)

\* Nota: apesar de termos usado campo de texto aqui para nome com o objetivo de exemplificar, o ideal para um formulário de canditura é usar um campo de aluno para permitir a correta criação de aluno no sistema.

Além de campo de texto, existem vários outros tipos de campo com configurações diferentes que serão apresentados no final desta seção.

Outra alternativa para a criação de campos de formulário de candidatura é a opção "Adicionar campos SISPOS/Sucupira/Aluno". Esta opção popula o formulário com diversas opções pré-configuradas para facilitar a criação:

![image](https://github.com/gems-uff/sapos/assets/327789/be271e3a-1dd3-4181-8014-931b14e49fbb)

A figura a seguir exibe o resultado deste formulário pré-configurado:

![image](https://github.com/gems-uff/sapos/assets/327789/1d886b68-2611-4a17-9f30-f969882e0dc9)

Note que mesmo com o formulário pré-configurado, é possível adicionar novos campos com a opção "Adicionar campo" ou reordenar os campos existentes.

A configuração de cada campo abre e fecha pelo ícone de olho da coluna Configuração ("Mostrar configuração" e "Esconder configuração"). Quando falta algo obrigatório na configuração, como as opções de uma seleção, aparece ao lado um ponto de exclamação com o aviso "Há algum problema nas configurações". O ícone "Pré-visualizar" da lista de formulários mostra o formulário como o candidato o verá, e o botão "Testar validações" confere as respostas digitadas ali sem gravar nada ("O formulário está válido"). O ícone de cópia duplica um formulário com todos os campos.

Campos com "Obrigatório" marcado aparecem com um asterisco vermelho ao lado do nome. O navegador confere a maior parte das regras antes do envio, e o SAPOS confere de novo ao receber o formulário. A mensagem de erro começa pelo nome do campo, como em "Nome da mãe não pode ficar em branco".

## Sincronização

A coluna Sincronizar liga um campo a um dado da candidatura ou da indicação de carta. No formulário do tipo "Formulário", as opções são Nome e Email. No do tipo "Carta de Recomendação", são Nome, Email e Telefone (carta). Cada opção pode ser usada por um único campo do formulário.

No formulário de candidatura, o campo sincronizado com Nome define o Nome Completo da candidatura, que aparece na lista de candidaturas, nos relatórios e nos emails. O campo sincronizado com Email define o email da inscrição, para onde vão o código de identificação e os avisos. Quando o formulário abre, os dois campos já vêm preenchidos com o nome e o email que a inscrição tem. Em edital sem "Fluxo com sessão", se o formulário não tiver campo sincronizado com Nome ou com Email, o formulário da inscrição nova mostra no topo as caixas "Nome Completo" e "Email". Em edital com "Fluxo com sessão", o nome e o email vêm da primeira tela e depois só mudam pelo campo sincronizado. A troca de email pelo candidato segue o que diz o item 3 da [Descrição resumida do processo](#descrição-resumida-do-processo).

No formulário de carta, os campos sincronizados vêm preenchidos com o nome, o email e o telefone que o candidato informou ao indicar a pessoa. O que o recomendador escrever neles passa a valer na indicação.

Os campos sincronizados ficam fora das colunas de campos dos relatórios, porque o nome e o email já aparecem nas colunas da candidatura.

O formulário pré-configurado por "Adicionar campos SISPOS/Sucupira/Aluno" já traz o campo Nome sincronizado com Nome e o campo Email sincronizado com Email.

## Opções fixas ou por consulta SQL

Seleção, Radio, Checkbox Múltiplo e Formações oferecem ao candidato uma lista de opções. Na configuração, a lista é digitada item a item ("Opções", com "Adicionar opção"), ou vem de uma consulta SQL, quando se marca "Popular opções com SQL" e se preenche "Opções (SQL)". A consulta retorna um ou dois valores por linha. Com dois, o primeiro é o que o candidato vê e o segundo é o que fica gravado. O SAPOS executa a consulta ao salvar o campo e, se ela der erro, recusa o salvamento com a mensagem do banco de dados. A consulta roda de novo cada vez que o formulário é aberto, e a lista acompanha o que estiver cadastrado no momento.

A seguir os tipos de campos são apresentados. Os tipos Consolidação e Email não aparecem na tela de formulários: eles existem só nos formulários de consolidação, descritos em [Consolidações](#consolidações).

## Arquivo

O candidato vê um botão para escolher um arquivo do computador. A configuração tem "Obrigatório" e "Extensões permitidas", lista em que cada extensão entra por "Adicionar extensão", escrita como termina o nome do arquivo (por exemplo, `.pdf`). O arquivo pode ter até 15 MB ("não pode ser maior do que 15MB"). Com extensões cadastradas, o SAPOS recusa o arquivo cujo nome não termina por uma delas ("possui extensão inválida. Opções permitidas: ..."). Quando nenhuma extensão foi cadastrada, valem documentos, imagens, áudio, vídeo e arquivos compactados: pdf, doc, docx, odt, rtf, txt, xls, xlsx, jpg, jpeg, png, gif, webp, heic, mp3, m4a, ogg, opus, mp4, mov, webm, zip, rar, 7z, tar.gz e tgz. A tela oferece também "Popular extensões permitidas com SQL", mas a conferência do arquivo usa só a lista digitada.

Depois de enviado, o arquivo aparece como link na visualização da inscrição. Se o SAPOS recusar o envio por algum outro campo, os arquivos escolhidos nessa tentativa não ficam guardados, e a tela avisa "Atenção! Caso algum arquivo tenha sido enviado na última submissão, é necessário selecioná-lo novamente!".

## Campo de Aluno

Liga a resposta a um atributo do cadastro de alunos, para que o mapeamento da candidatura (veja [Mapeamento para aluno e matrícula](#mapeamento-para-aluno-e-matrícula)) preencha o aluno com ela. Na configuração, "Campo" escolhe o atributo entre os do formulário de alunos, com o nome que ele tem lá (Nome, CPF, Data de nascimento, Nome da mãe e assim por diante). O candidato vê o mesmo componente que a tela de alunos usa para aquele atributo, como a lista de opções de Sexo e o calendário das datas. Na maior parte dos atributos, a única outra configuração é "Obrigatório". Data de nascimento e Data de expedição da identidade seguem a regra do tipo Data.

Cinco atributos têm tratamento próprio. Logradouro, Residência, Naturalidade e Cursos dão lugar a Logradouro\*, Residência\*, Naturalidade\* e Cursos\*, e a configuração avisa "Este campo não possui mapeamento 1:1 para campo de aluno. Pode ser que a importação não esteja implementada ou funcione parcialmente". Residência\* e Naturalidade\* se comportam como o tipo Cidade, Estado, País. Logradouro\*, como Logradouro, Número. Cursos\*, como Formações. A Foto se comporta como Arquivo e aceita sempre arquivos .jpg, além das extensões cadastradas. Para ela, o candidato escolhe entre enviar um arquivo e tirar a foto pela câmera do computador, com os links "Webcam", "Arquivo" e "Tirar foto".

## Checkbox Múltiplo

Uma caixa de marcar para cada opção, e o candidato marca quantas quiser dentro dos limites. A configuração tem "Quantidade mínima", "Quantidade máxima", "Exibir Verticalmente" (uma opção por linha), a lista de opções e "Opções selecionadas por padrão", que vêm marcadas quando o formulário abre. Quantidade máxima vazia ou zero não limita, e a mínima não pode passar da máxima ("Quantidade mínima não pode ser maior do que quantidade máxima"). Quando o candidato atinge a quantidade máxima, as caixas restantes ficam desabilitadas. Com menos marcações que a mínima, o SAPOS recusa o envio ("precisa ter no mínimo 2 opções selecionadas").

## Checkbox Único

Uma caixa de marcar, para respostas de sim ou não. A única configuração é "Valor padrão", que faz a caixa vir marcada. Não há obrigatoriedade.

## Cidade, Estado, País

Três caixas lado a lado, na ordem País, Estado e Cidade. Enquanto o candidato digita, cada caixa sugere os países, estados e cidades cadastrados no SAPOS, mas aceita também o que for digitado fora da lista. A configuração tem "Obrigatório", que exige a cidade, "Estado Obrigatório" e "País Obrigatório".

## Data

Caixa de texto com calendário, que vai de cem anos atrás a dez anos à frente. A data é escrita no formato DD/MM/AAAA, e outra forma é recusada ("possui formato errado de data. Use DD/MM/YYYY"). A configuração tem "Obrigatório", "Valor padrão" e "Placeholder", um texto de exemplo que aparece apagado dentro da caixa vazia.

## Formações

Lista de formações acadêmicas que o candidato monta com "Adicionar formação" e "Remover formação". Cada formação tem Nível, Situação, Instituição, Curso, Cidade/Estado, CR ou conceito obtido, Intervalo do CR ou conceito, Data de Início e Data de Fim. Nível e Situação são listas de opções. Instituição e Curso sugerem as instituições e os cursos cadastrados (veja FORMAÇÃO no [Manual do SAPOS](https://github.com/gems-uff/sapos/wiki/Manual-do-SAPOS)), e o curso sugerido é o da instituição digitada. Cidade/Estado tem duas caixas, Estado e Cidade, também com sugestões. Intervalo do CR ou conceito sugere formas como "[0, 10]" e "[F, A]". As datas têm calendário e seguem o formato DD/MM/AAAA.

A configuração tem "Níveis" e "Situações", as opções das duas listas, ambas obrigatórias e cada uma com a alternativa de vir de consulta SQL. Abaixo delas, a tabela Campos tem uma linha por item da formação, com as colunas Esconder (o item some do formulário), Nome (substitui o rótulo do item), Descrição e Obrigatório. No formulário pré-configurado, o campo Formação Escolar usa Cursos\* com os níveis Graduação, Mestrado, Doutorado e Curso e as situações Em andamento e Concluído.

No formulário do candidato, um campo de Formações forma um bloco próprio, com o nome do campo como título.

## Grupo

Não recebe resposta. O Grupo abre uma seção do formulário, com o nome do campo como título e a descrição logo abaixo, e reúne os campos que vêm depois dele até o próximo Grupo. O candidato recolhe e expande a seção pelos links "Ocultar" e "Mostrar". Não há configuração, e o Grupo não aparece nos relatórios.

## HTML

Texto fixo no meio do formulário, usado para instruções e avisos. Ele é escrito em HTML na configuração. Ao exibir o texto ao candidato, o SAPOS mantém parágrafos, listas, links, tabelas e imagens e retira scripts, estilos e quadros embutidos (iframe). O campo HTML não aparece na visualização da inscrição nem nos relatórios. O formulário pré-configurado começa por um campo HTML, Introdução, que explica o asterisco dos campos obrigatórios e o email de confirmação.

## Logradouro, Número

Duas caixas, Logradouro e Número. A configuração tem "Obrigatório", que exige o logradouro, e "Número Obrigatório".

## Número

Caixa numérica, que aceita valores com casas decimais. A configuração tem "Obrigatório", "Valor padrão" e "Placeholder". O SAPOS recusa o que não for número ("não é um número").

## Radio

Uma lista de opções em que o candidato escolhe uma só. A configuração tem "Obrigatório", "Exibir Verticalmente" (uma opção por linha), "Valor padrão" e a lista de opções. Marcado "Valor padrão", a caixa ao lado recebe a opção que já vem escolhida quando o formulário abre.

## Seleção

Uma lista suspensa em que o candidato escolhe uma opção. A configuração tem "Obrigatório", "Valor padrão" e a lista de opções. Com "Valor padrão" desmarcado, a lista abre na primeira opção. Marcado, a caixa ao lado decide como a lista abre:

- com uma das opções, a lista abre nela, e o campo não obrigatório oferece também uma opção em branco;
- vazia, a lista abre em branco;
- com um texto que não é opção, como "Selecione", a lista abre mostrando esse texto, que não vale como resposta.

## Texto

Caixa de texto de uma linha. A configuração tem "Obrigatório", "Valor padrão" e "Placeholder".

## Texto longo

Caixa de texto de várias linhas. A configuração tem "Obrigatório", "Valor padrão", "Linhas" e "Colunas", que dão o tamanho da caixa (5 linhas e 40 colunas quando ficam em branco).

# Criação de edital de seleção

A coordenação ou a secretaria cadastra o edital na página "Editais" do menu "Seleção", pela opção "Criar Edital de Seleção". O edital tem os seguintes campos:

- Nome, Ano e Semestre: o título do edital é o nome seguido do ano e do semestre, como em "Mestrado (2027.1)". É esse título que aparece nas páginas do candidato, nos emails e nos relatórios.
- URL: o endereço curto do edital na página pública de inscrições, que fica em `<endereço do SAPOS>/admissions/<URL>`. Em branco, o endereço usa o número interno do edital. A URL não pode ser só um número ("não pode ser um número"), nem repetir a de outro edital que ainda não terminou e cujo período de inscrição se sobrepõe ao deste ("já está sendo usada no mesmo intervalo por outro processo aberto").
- Data de início e Data de fim: o período de inscrição. Fora dele, o edital não aceita inscrições novas. A data de fim não pode ser anterior à de início.
- Data limite de edição: até quando o candidato pode modificar a inscrição já enviada. Em branco, o limite é a data de fim. Com uma data posterior ao fim, o edital deixa de aceitar inscrições novas na data de fim, mas o candidato continua modificando a sua e os recomendadores continuam enviando cartas até a data limite. Nesse intervalo, a página do edital já não abre, e o candidato chega à inscrição pelo link do email ou por "Recuperar inscrição em andamento", na página que lista os processos seletivos.
- Modelo de Formulário: o formulário que o candidato preenche. A escolha se limita aos formulários do tipo "Formulário", e o campo é obrigatório.
- Modelo de Carta de Recomendação, Mínimo de Cartas e Máximo de Cartas: o edital pede cartas quando Mínimo ou Máximo está preenchido e o Máximo não é zero. Nesse caso, o modelo de carta, escolhido entre os formulários do tipo "Carta de Recomendação", é obrigatório. Máximo em branco não limita a quantidade, e o Máximo não pode ser menor que o Mínimo ("Máximo de cartas não pode ser menor que mínimo"). O formulário do candidato já abre com tantas indicações quanto o Mínimo pede, e o SAPOS recusa a inscrição com menos indicações que o Mínimo ("É necessário indicar ao menos 2 pessoas") ou mais que o Máximo.
- Permitir mais de uma inscrição da mesma pessoa: desmarcado, um email faz uma única inscrição no edital. Em edital com "Fluxo com sessão", quem tenta começar outra inscrição com o email de uma inscrição já enviada recebe "Já existe uma inscrição preenchida para este email. Use a opção de recuperar inscrição". Marcado, cada início de inscrição cria uma inscrição nova, com código próprio.
- Fluxo com sessão: marcado quando o edital é criado. Com ele, o candidato informa nome e email na página do edital, recebe o código de identificação por email e o digita para abrir o formulário. Só o navegador em que o código foi digitado abre a inscrição. Em outro navegador, o candidato vê "Acesso não autorizado à inscrição" e precisa passar de novo por "Recuperar inscrição em andamento". Sem o fluxo com sessão, a página do edital leva direto ao formulário, a inscrição só passa a existir quando o candidato a envia, e o link que segue por email abre a inscrição em qualquer navegador.
- Visível na lista de seleções: marcado quando o edital é criado. O edital aberto e visível aparece na página pública que lista os processos seletivos. Desmarcado, ele some da lista, mas continua aceitando inscrições pelo endereço direto.
- Equipe pode editar: libera, nas candidaturas deste edital, a ação "Editar especial" para administrador, coordenação e secretaria (veja [Edição de candidaturas](#edição-de-candidaturas)).
- Equipe pode desfazer consolidação: libera, nas candidaturas deste edital, a ação "Desfazer última consolidação" (veja [Consolidação de fases](#consolidação-de-fases)).
- Nível da matrícula, Tipo da matrícula, Campo de número da matrícula e Data de admissão da matrícula: os valores que o mapeamento da candidatura grava na matrícula (veja [Mapeamento para aluno e matrícula](#mapeamento-para-aluno-e-matrícula)).
- Fases e Rankings: as fases de avaliação do edital e as classificações calculadas sobre os candidatos, descritas a seguir.

A lista de editais mostra Ano, Semestre, Nome, URL, as três datas, Inscritos (as inscrições já enviadas) e Aberto. A URL é um link para a página pública do edital e, depois da data de fim, vem seguida de "(Fechado)". Cada edital tem os ícones "Gerenciar Fases", "Rankings", "Resumo das Inscrições", "Relatório Completo de Inscrições", "Relatório Completo em .xls" e o de cópia, que cria um edital novo com os mesmos campos, fases e rankings. O Visualizar do edital lista as candidaturas.

# Uso por candidatos

A página pública de inscrições fica em `<endereço do SAPOS>/admissions`, sem login. Ela tem o título "Processos seletivos", diz quantos processos estão abertos e mostra, para cada edital aberto e visível, o nome, o link "Iniciar processo seletivo" e o prazo (a data de fim). Abaixo, a área "Recuperar inscrição em andamento" pede o Email e o Código de Identificação e abre a inscrição pelo botão "Buscar". O link "Esqueci meu código de identificação" troca o pedido do código pelo envio dele ao email, e "Usar código de identificação" volta ao pedido. Quando a instalação usa reCAPTCHA, as telas públicas pedem a confirmação dele.

Em edital com "Fluxo com sessão", a página do edital pede Nome Completo e Email em "Informações básicas" e tem o botão "Iniciar inscrição". O SAPOS envia o código de identificação ao email e mostra "Enviamos o código de identificação para ... Informe-o abaixo para continuar a inscrição.", já com o formulário de recuperação aberto e o email preenchido. Digitado o código, abre o formulário da inscrição. Os links "Recuperar inscrição em andamento" e "Criar nova inscrição" alternam entre as duas partes da página. Em edital sem fluxo com sessão, "Iniciar processo seletivo" leva direto ao formulário.

O formulário da inscrição traz o título do edital e os campos do modelo de formulário. Quando o edital pede cartas, vem depois a seção "Cartas de Recomendação", com a quantidade mínima e a máxima e, para cada indicação, Email do Indicado, Nome do Indicado e Telefone do Indicado. Os links "Adicionar carta" e "Remover carta" somem quando a quantidade chega ao máximo ou ao mínimo. O botão de envio diz "Enviar inscrição" na primeira vez e "Modificar inscrição" nas seguintes. Se algo estiver errado, a tela lista os erros sob "Não foi possível prosseguir com a inscrição".

Enviada a inscrição, o SAPOS manda ao candidato o email "Inscrição realizada", com o código e o link da inscrição, e, a cada modificação, o email "Inscrição em processo seletivo alterada". Cada indicação nova recebe o email "Carta de recomendação solicitada", com o link para a carta. Em edital sem fluxo com sessão, o candidato volta à lista de processos com o aviso de que o código e o link foram enviados ao email.

A página da inscrição tem o bloco "Inscrição", com a situação ("Inscrição em andamento", "Inscrição realizada (aguardando cartas)" enquanto faltam cartas para o mínimo, ou "Inscrição realizada"), o Código de Identificação, o Nome Completo e o Email. Logo abaixo vem o link que a situação permite: "Continuar inscrição", enquanto ela não foi enviada e o período de inscrição está aberto; "Modificar inscrição", até a data limite de edição; ou "Preencher formulário de ..." e "Editar formulário de ...", quando a fase em que a candidatura está tem formulário de candidato (veja [Fases](#fases)). Os blocos seguintes mostram os rankings e os formulários de fase que o candidato pode ver, o bloco "Dados", com as respostas, e o bloco "Cartas de Recomendação", com o nome, o email e o telefone de cada indicado e a situação da carta (Aguardando ou Recebida).

O código de identificação, a recuperação pelo email e a troca de email da inscrição estão descritos no item 3 da [Descrição resumida do processo](#descrição-resumida-do-processo).

# Uso por quem deve enviar carta de recomendação

O indicado recebe o email "Carta de recomendação solicitada", que diz quem pediu a carta e para qual edital e traz um link próprio, sem login. A página "Carta de Recomendação" mostra o candidato ("Preencher carta de recomendação para"), o indicado ("Carta solicitada a") e o processo seletivo, seguidos dos campos do modelo de carta e do botão "Enviar carta". Enviada a carta, o SAPOS volta à lista de processos com "Carta enviada com sucesso!", e a indicação passa a Recebida na página do candidato. O mesmo link reabre a carta com o aviso "Esta carta já foi enviada. O formulário abaixo pode ser usado para atualizá-la.".

O link funciona enquanto o edital aceita inscrições ou modificações, até a data limite de edição. Depois disso, ou com um link que não existe, a página avisa que o processo está fechado ou que a carta não existe.

Enquanto a carta não foi enviada, o candidato pode trocar o email do indicado. O SAPOS gera então um link novo e o manda ao endereço novo, e o link antigo deixa de funcionar. Depois de enviada a carta, o candidato não muda mais o email do indicado. Para pedir a carta a outra pessoa, ele remove a indicação e cria outra.



