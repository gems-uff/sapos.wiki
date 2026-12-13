**(This page is in Portuguese because it is intended for SAPOS final users)**

Este manual descreve o processo de seleção de alunos para ingresso no programa pelo SAPOS. As partes seguem a ordem em que quem conduz um processo seletivo usa as telas do menu "Seleção":

- [Descrição resumida do processo](#descrição-resumida-do-processo)
- [Criação de formulários](#criação-de-formulários), com os tipos de campo
- [Consolidações](#consolidações)
- [Comitês](#comitês)
- [Fases](#fases)
- [Configurações de Ranking e Seletor de Ranking](#configurações-de-ranking-e-seletor-de-ranking)
- [Criação de edital de seleção](#criação-de-edital-de-seleção)
- [Uso por candidatos](#uso-por-candidatos)
- [Uso por quem deve enviar carta de recomendação](#uso-por-quem-deve-enviar-carta-de-recomendação) (opcional)
- [Candidaturas](#candidaturas), com a avaliação pelos comitês e a edição pela equipe
- [Consolidação de fases](#consolidação-de-fases)
- [Rankings do edital](#rankings-do-edital)
- [Mapeamento para aluno e matrícula](#mapeamento-para-aluno-e-matrícula)
- [Relatórios de inscrições](#relatórios-de-inscrições)

Comitês, fases, consolidações e rankings são opcionais. Um edital sem fases recebe inscrições, cartas e relatórios, e as candidaturas podem ser mapeadas para alunos diretamente.

# Descrição resumida do processo

O processo de seleção em um determinado período ocorre da seguinte forma:

1. A coordenação cadastra formulários de seleção e de carta de recomendação (caso se aplique)

2. A coordenação ou secretaria cadastra editais de seleções para cada processo seletivo (e.g., mestrado, doutorado), indicando os formulários usados e as datas.

3. Durante o período indicado no edital, candidatos preenchem o formulário. O código de identificação da inscrição, que permite alterá-la ou visualizá-la, é enviado só por email, para o endereço da inscrição, e a tela não o exibe. Em edital com "Fluxo com sessão", o candidato informa nome e email, recebe o código e o digita para abrir o formulário. Nos demais, recebe o código e o link ao enviar o formulário. Quem perder o código pode pedi-lo de novo pela opção "Esqueci meu código de identificação", que o reenvia ao email da inscrição. Se o SAPOS não estiver enviando emails, o candidato é orientado a procurar a secretaria do programa. O email da inscrição tem de ser um endereço válido. Quando o candidato altera o email no formulário, a troca só vale depois de confirmada por um link que o SAPOS envia ao endereço novo, válido por dois dias. Até a confirmação, continuam valendo o email e o código de identificação anteriores, e a tela da inscrição oferece a opção "Desistir da troca de e-mail". Confirmada a troca, o código é renovado e enviado ao endereço novo.

4. Se o edital cadastrado considerar carta de recomendação, indicados pelos candidatos recebem email diretamente do SAPOS com link único para o preenchimento

5. A coordenação ou secretaria pode baixar relatórios em PDF ou XLSX com as inscrições dos candidatos, ou visualizar a lista no edital de seleção. Nas telas internas, o código de identificação inteiro aparece só para quem gerencia o processo seletivo (administrador, coordenação e secretaria). Os demais, como os membros das comissões, veem apenas o identificador da inscrição, formado pelos seis primeiros caracteres do código.

6. Se o edital tem fases, os membros dos comitês de cada fase avaliam as candidaturas pelos formulários da fase, e a coordenação ou secretaria consolida a fase, o que aprova, mantém ou reprova cada candidatura e calcula os rankings marcados para ela.

7. A coordenação ou secretaria mapeia as candidaturas escolhidas para alunos e matrículas do SAPOS.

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

No formulário de candidatura, o campo sincronizado com Nome define o Nome Completo da candidatura, que aparece na lista de candidaturas, nos relatórios e nos emails. O campo sincronizado com Email define o email da inscrição, para onde vão o código de identificação e os avisos. Quando o formulário abre, os dois campos já vêm preenchidos com o nome e o email que a inscrição tem. Em edital sem "Fluxo com sessão", se o formulário não tiver campo sincronizado com Nome ou com Email, o formulário da inscrição nova mostra no topo as caixas "Nome Completo" e "Email". Em edital com "Fluxo com sessão", o nome e o email vêm da primeira tela e depois só mudam pelo campo sincronizado. A troca de email pelo candidato segue o que diz o item 3 da [Descrição resumida do processo](#descrição-resumida-do-processo). O campo sincronizado com Email aparece ao candidato como campo de email, e o navegador não envia o formulário enquanto o valor não for um endereço. A exceção é a inscrição antiga cujo email gravado não é um endereço válido: nela o campo aparece como texto comum, para que o candidato consiga alterar o resto da inscrição.

No formulário de carta, os campos sincronizados vêm preenchidos com o nome, o email e o telefone que o candidato informou ao indicar a pessoa. O que o recomendador escrever neles passa a valer na indicação.

Os campos sincronizados ficam fora das colunas de campos dos relatórios, porque o nome e o email já aparecem nas colunas da candidatura.

O formulário pré-configurado por "Adicionar campos SISPOS/Sucupira/Aluno" já traz o campo Nome sincronizado com Nome e o campo Email sincronizado com Email.

## Opções fixas ou por consulta SQL

Seleção, Radio, Checkbox Múltiplo e Formações oferecem ao candidato uma lista de opções. Na configuração, a lista é digitada item a item ("Opções", com "Adicionar opção"), ou vem de uma consulta SQL, quando se marca "Popular opções com SQL" e se preenche "Opções (SQL)". A consulta retorna um ou dois valores por linha. Com dois, o primeiro é o que o candidato vê e o segundo é o que fica gravado. O SAPOS executa a consulta ao salvar o campo e, se ela der erro, recusa o salvamento com a mensagem do banco de dados. A consulta roda de novo cada vez que o formulário é aberto, e a lista acompanha o que estiver cadastrado no momento.

A seguir os tipos de campos são apresentados. Os tipos Consolidação e Email não aparecem na tela de formulários: eles existem só nos formulários de consolidação, descritos em [Consolidações](#consolidações).

![<pré-visualização de um formulário de inscrição com campos HTML, Grupo, Campo de Aluno, Cidade, Estado, País, Logradouro, Número, Número, Seleção, Checkbox Múltiplo, Radio, Texto, Data, Texto longo, Formações, Arquivo e Checkbox Único>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-tipos-campo.png)

## Arquivo

O candidato vê um botão para escolher um arquivo do computador. A configuração tem "Obrigatório" e "Extensões permitidas", lista em que cada extensão entra por "Adicionar extensão", escrita como termina o nome do arquivo (por exemplo, `.pdf`). O arquivo pode ter até 15 MB, ou menos quando o administrador baixa o limite pela variável max_upload_size_mb (veja a tela de variáveis no [Manual do SAPOS](https://github.com/gems-uff/sapos/wiki/Manual-do-SAPOS)). O limite vale para todo campo de arquivo dos formulários do processo seletivo, inclusive os das cartas e das fases, e o navegador o confere antes do envio; a mensagem traz o limite em vigor ("não pode ser maior do que 15MB"). Com extensões cadastradas, o SAPOS recusa o arquivo cujo nome não termina por uma delas ("possui extensão inválida. Opções permitidas: ..."). Quando nenhuma extensão foi cadastrada, valem documentos, imagens, áudio, vídeo e arquivos compactados: pdf, doc, docx, odt, rtf, txt, xls, xlsx, jpg, jpeg, png, gif, webp, heic, mp3, m4a, ogg, opus, mp4, mov, webm, zip, rar, 7z, tar.gz e tgz. A tela oferece também "Popular extensões permitidas com SQL", mas a conferência do arquivo usa só a lista digitada.

Depois de enviado, o arquivo aparece como link na visualização da inscrição. Se o SAPOS recusar o envio, por um arquivo grande demais ou por qualquer outro campo, os arquivos escolhidos nessa tentativa não ficam guardados: os campos de arquivo voltam como estavam gravados e, se algum arquivo tinha sido escolhido, a tela avisa "Atenção! Os arquivos enviados na última submissão não foram gravados: é necessário selecioná-los novamente!". Vale para o formulário de inscrição, para os formulários de fase que o candidato preenche e para a carta de recomendação.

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

Não recebe resposta. O Grupo abre uma seção do formulário, com o nome do campo como título e a descrição logo abaixo, e reúne os campos que vêm depois dele até o próximo Grupo. O candidato recolhe e expande a seção pelos links "Ocultar" e "Mostrar". Quando o envio é barrado por um campo que está numa seção recolhida, o formulário expande a seção e mostra a mensagem no campo. Não há configuração, e o Grupo não aparece nos relatórios.

## HTML

Texto fixo no meio do formulário, usado para instruções e avisos. Ele é escrito em HTML na configuração. Ao exibir o texto ao candidato, o SAPOS mantém parágrafos, listas, links, tabelas e imagens e retira scripts, estilos e quadros embutidos (iframe). O campo HTML não aparece na visualização da inscrição nem nos relatórios. O formulário pré-configurado começa por um campo HTML, Introdução, que explica o asterisco dos campos obrigatórios e o email de confirmação.

## Logradouro, Número

Duas caixas, Logradouro e Número. A configuração tem "Obrigatório", que exige o logradouro, e "Número Obrigatório".

## Número

Caixa numérica, que aceita valores com casas decimais. A configuração tem "Obrigatório", "Valor padrão" e "Placeholder". O SAPOS recusa o que não for número ("não é um número").

## Radio

Uma lista de opções em que o candidato escolhe uma só. A configuração tem "Obrigatório", "Exibir Verticalmente" (uma opção por linha), "Valor padrão" e a lista de opções. Marcado "Valor padrão", a caixa ao lado recebe a opção que já vem escolhida quando o formulário abre.

## Seleção

Uma lista suspensa em que o candidato escolhe uma opção. A configuração tem "Obrigatório", "Valor padrão" e a lista de opções. Com "Valor padrão" desmarcado, a lista do campo não obrigatório abre na primeira opção, e a do obrigatório abre em branco. Marcado, a caixa ao lado decide como a lista abre:

- com uma das opções, a lista abre nela, e o campo não obrigatório oferece também uma opção em branco;
- vazia, a lista abre em branco;
- com um texto que não é opção, como "Selecione", a lista abre mostrando esse texto, que não vale como resposta.

## Texto

Caixa de texto de uma linha. A configuração tem "Obrigatório", "Valor padrão" e "Placeholder".

## Texto longo

Caixa de texto de várias linhas. A configuração tem "Obrigatório", "Valor padrão", "Linhas" e "Colunas", que dão o tamanho da caixa (5 linhas e 40 colunas quando ficam em branco).

# Consolidações

A página "Consolidações" do menu "Seleção" cadastra os modelos de consolidação, pela opção "Criar Modelo de Consolidação". Um modelo de consolidação é um formulário que o SAPOS preenche sozinho quando uma fase é consolidada: cada campo calcula um valor a partir da candidatura e das avaliações, ou envia um email. A fase indica o modelo que usa no campo "Consolidação" (veja [Fases](#fases)).

O modelo tem Nome, Descrição e os campos, com as colunas Ordem, Campo, Descrição, Tipo e Configuração. Há dois tipos de campo:

- Consolidação: o campo "Código", escrito em [Liquid](https://shopify.dev/docs/api/liquid/), produz o valor que fica gravado. "Tipo do resultado" (Número, Texto ou Data) diz como esse valor é comparado em condições e rankings. O código enxerga `process` (o edital), `application` (a candidatura), `fields`, com o valor de cada campo da candidatura pelo nome, como em `{{ fields["Nome"] }}`, e `committees`, a lista dos formulários individuais preenchidos pelos membros na fase. A ajuda da tela traz exemplos de média e mediana de um campo dos formulários individuais: `{{- committees | avg: 'Nota' -}}` e `{{- committees | median: 'Nota' -}}`.
- Email: "Template do Destinatário" (que vem com `{{ application.email }}`), "Template do Assunto" e "Template do Corpo", todos obrigatórios e com as mesmas variáveis. O email sai no momento da consolidação, e o campo guarda o destinatário, o assunto e o corpo enviados.

![<modelo de consolidação com três campos do tipo Consolidação e a configuração do campo Nota final aberta, com o código Liquid>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-consolidacao-modelo.png)

Os dois tipos têm também "Condição", no editor descrito em [Comitês](#comitês). Com a condição falsa, o campo não é calculado nem enviado e recebe o valor "[Pulou]". Os campos são calculados na Ordem, e cada um já enxerga em `fields` o resultado dos anteriores.

O "Formato do template" oferece Liquid e, conforme o tipo, Ruby ou ERB, mas o SAPOS não aceita criar nem alterar campo nos dois últimos ("Não é possível fazer alterações em template ERB ou Ruby. Converta para Liquid e altere o formato"). Os campos antigos nesses formatos continuam sendo executados.

Ao consolidar de novo uma candidatura que já passou pela consolidação da fase, como a que ficou em Erro ou continuou na mesma fase, o SAPOS calcula só os campos que ainda não têm valor. Os valores já gravados ficam como estavam, e os emails já enviados não saem de novo. A ação "Desfazer última consolidação" apaga o resultado de consolidação da fase de destino (veja [Consolidação de fases](#consolidação-de-fases)).

Administrador e coordenação cadastram os modelos. A secretaria só consulta.

# Comitês

A página "Comitês" do menu "Seleção" cadastra os grupos de usuários que avaliam as candidaturas, pela opção "Criar Comitê". O comitê tem Nome, Condições e Membros. A lista mostra também as fases que usam o comitê, mas a ligação entre fase e comitê é feita na tela de [Fases](#fases). O ícone de cópia duplica um comitê com os membros e as condições.

Os membros são usuários do SAPOS. O subformulário Membros tem cinco botões:

- "Adicionar usuário": uma linha para escolher um usuário.
- "Adicionar todos professores credenciados": os usuários ligados a um professor com credenciamento em vigor na data de hoje.
- "Adicionar todos professores": os usuários com o papel Professor.
- "Adicionar toda coordenação" e "Adicionar toda secretaria": os usuários com esses papéis.

Os botões só acrescentam linhas ao formulário, e nada é gravado até o comitê ser salvo. Eles não descartam quem já é membro, e o mesmo usuário pode ficar em duas linhas.

![<formulário de comitê com três membros e os botões que acrescentam usuários>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-comite.png)

As Condições dizem quais candidaturas o comitê avalia. O comitê sem condição avalia todas as candidaturas das fases a que está ligado. O mesmo editor de condições aparece nas fases, nos modelos de consolidação e nos rankings. O "Modo" da raiz pode ser "Nenhuma", "Condição", "E" ou "Ou". "E" e "Ou" reúnem várias condições, acrescentadas por "Adicionar condição", que podem ser, por sua vez, outros "E" e "Ou". "E" exige todas, e "Ou", pelo menos uma. Cada condição simples tem:

- Campo: o nome de um campo de formulário, que a tela sugere enquanto se digita, ou um dado da candidatura: Nome Completo, Email, Código de Identificação, Situação, Identificador, Fase, Recomendações solicitadas ou Recomendações preenchidas. O SAPOS recusa o nome que não existe ("Campo não encontrado").
- Operador: "Contém", "Começa com", "Termina com", "=", "!=", ">=", "<=", ">", "<", "Nulo" e "Não nulo". "=", "!=" e os três operadores de texto comparam o texto exato, com maiúsculas e acentos. Os de ordem comparam pelo tipo do campo, como número ou data. "Nulo" vale para o campo sem nenhum valor, e um texto vazio não conta como nulo.
- Valor: o valor comparado, que some para "Nulo" e "Não nulo".

Num campo de lista, como Checkbox Múltiplo, a condição vale se algum dos itens marcados a satisfaz. O valor de um campo é procurado primeiro nos formulários compartilhados, de candidato e de consolidação das fases, do mais recente para o mais antigo, depois no formulário de inscrição, depois nos rankings e, por fim, nos dados da candidatura. Os formulários individuais dos membros não entram nessa busca.

Administrador, coordenação e secretaria cadastram comitês. A escolha de um usuário por "Adicionar usuário" e a gravação das condições dependem de acessos que a secretaria não tem, e ela fica com os botões que acrescentam usuários em lote.

# Fases

A página "Fases" do menu "Seleção" cadastra as etapas de avaliação, pela opção "Criar fase". O mesmo cadastro de fase pode ser usado por vários editais, e cada edital diz em que ordem percorre as suas (veja [Criação de edital de seleção](#criação-de-edital-de-seleção)). Administrador e coordenação usam essa tela. A fase tem os seguintes campos:

- Nome.
- Formulário individual: cada avaliador preenche o seu, separado dos demais. Os preenchimentos formam a lista `committees` usada pelos modelos de consolidação.
- Formulário compartilhado: um único preenchimento por candidatura, que qualquer avaliador faz e que vale por todos.
- Consolidação: o modelo de consolidação calculado quando a fase é consolidada.
- Formulário de candidato: preenchido pelo próprio candidato, na página da inscrição, enquanto a candidatura está na fase ("Preencher formulário de ..." e "Editar formulário de ...").
- Comitê pode editar candidato?: o avaliador altera o formulário de inscrição e o formulário de candidato.
- Candidato pode editar: o candidato altera o formulário de inscrição enquanto a candidatura está na fase. Sem a marca, ele vê as respostas sem poder mudá-las.
- Candidato pode ver preenchimento de formulário individual, de formulário compartilhado e de consolidação: cada marca mostra ao candidato, na página da inscrição, o bloco correspondente.
- Comitê pode ver preenchimento de formulário individual de outros membros: sem a marca, cada avaliador vê só o próprio formulário individual.
- Condição de aprovação e Condição de não-reprovação: decidem o resultado da consolidação, como descrito abaixo.
- Comitês: os comitês que avaliam a fase.

Os formulários individual, compartilhado e de candidato são escolhidos entre os do tipo "Formulário", e a consolidação, entre os modelos de consolidação. As marcas de edição e de visibilidade valem conforme a fase em que a candidatura está no momento. O ícone de cópia duplica uma fase com os comitês e as condições.

![<formulário de fase com formulário individual, consolidação, marcas de edição e visibilidade, condição de aprovação e comitê>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-fase.png)

Quando uma candidatura entra numa fase, os avaliadores dela são os membros de todos os comitês da fase cujas condições a candidatura satisfaz. O SAPOS cria então as pendências da fase: uma "Individual" para cada avaliador, se a fase tem formulário individual, uma "Compartilhado" para cada avaliador, se tem formulário compartilhado, e uma "Candidato", se tem formulário de candidato. A pendência passa de "Pendente" a "Realizado" quando o formulário correspondente é enviado, e a compartilhada se resolve para todos os avaliadores de uma vez. Sem nenhum comitê cuja condição a candidatura satisfaça, a pendência fica sem avaliador e aparece como "Sem comitê válido" em Gerenciar Fases. A escolha dos avaliadores é refeita para as candidaturas ainda não consolidadas na fase sempre que se altera um comitê, um membro, uma condição, a fase ou a ligação entre fase e comitê. Mudar as respostas da candidatura não refaz a escolha.

Ao consolidar a fase, cada candidatura passa por estes passos:

1. Se a fase tem consolidação, o SAPOS calcula o modelo. Um erro no cálculo deixa a candidatura na situação Erro, com o motivo.
2. Se a candidatura satisfaz a Condição de aprovação, fica Aprovado e, se houver, segue para a próxima fase do edital. Sem condição de aprovação, todas as candidaturas são aprovadas.
3. Se não satisfaz a de aprovação mas satisfaz a Condição de não-reprovação, continua na mesma fase, sem situação. Sem condição de não-reprovação, nenhuma candidatura fica nesse caso.
4. Nos demais casos, fica Reprovado.

Uma condição que cita campo inexistente leva a candidatura à situação Erro, com a mensagem. Na fase que tem consolidação, as condições enxergam também os campos calculados por ela.

# Configurações de Ranking e Seletor de Ranking

Um ranking ordena as candidaturas de um edital por um ou mais campos e distribui entre elas as vagas, separadas por tipo. Ele se monta em duas telas do menu "Seleção". Em "Seletor de Ranking" ficam as condições para ocupar cada tipo de vaga, e em "Configurações de Ranking", a ordenação e as vagas. O edital escolhe quais configurações usa e quando elas são calculadas (veja [Rankings do edital](#rankings-do-edital)). Administrador, coordenação e secretaria usam as duas telas.

## Seletor de Ranking

O seletor tem Nome e Condição, montada com o mesmo editor das condições de comitê (veja [Comitês](#comitês)). Por exemplo, um seletor "Cotista" com a condição de que o campo de cota do formulário tenha a opção de cotista marcada. Sem condição, o seletor aceita qualquer candidato. Um seletor pode ser usado por várias configurações, e excluí-lo exclui também as linhas de processo que o usam, em todas elas.

![<seletor de ranking com uma condição E que reúne duas condições>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-seletor-ranking.png)

## Configurações de Ranking

A configuração tem os seguintes campos:

- Nome: também dá nome aos dois resultados que o ranking grava em cada candidatura, "Posição/<Nome>" e "Seletor/<Nome>". Esses resultados podem ser usados como campos em outros rankings, em condições e nos relatórios. Renomear a configuração renomeia os dois, e o que citava o nome antigo deixa de encontrá-los.
- Precondição: só as candidaturas que satisfazem a condição entram no ranking. Sem precondição, entram todas as candidaturas do edital, em qualquer fase e situação.
- Em caso de condição inválida: o que acontece quando a precondição ou a condição de um seletor cita um campo que a candidatura não tem. Com "Ignorar", a condição é tratada como falsa. Com "Erro - seletores e precondição", "Erro - apenas em seletores" (o valor inicial) ou "Erro - apenas em precondição", o cálculo para com erro nos casos indicados e trata como falsa a condição dos demais.
- Em caso de coluna de ranking inexistente: com "Erro" (o valor inicial), o cálculo para quando uma candidatura não tem um campo das colunas de ordenação. Com "Ignorar", essa candidatura fica fora do ranking.
- Candidato pode ver posição: mostra ao candidato ranqueado, na página da inscrição, um bloco com o nome da configuração, a posição e o seletor.
- Colunas de ordenação: pelo menos uma. Cada coluna tem Nome, o campo usado, que a tela sugere enquanto se digita e que tem de existir, e Ordem, DESC (do maior para o menor) ou ASC. O ranking ordena pela primeira coluna, desempata pela segunda e assim por diante, na ordem em que as colunas foram cadastradas.
- Grupos de vagas: cada grupo tem Nome e Vagas. Vagas em branco não limitam.
- Processo: pelo menos uma linha. Cada linha tem Ordem (reordenada pelas setas), Vagas, Grupo, Seletor de Ranking e Passada (1 quando não preenchida). A tela lembra que, com as vagas em branco, o processo consome as do grupo e que, com o grupo em branco, as vagas do processo são independentes. O Grupo é digitado e tem de ser o nome exato de um dos grupos de vagas ("Processo com grupo ... que não existe nos grupos de vagas").

![<configuração de ranking com precondição, colunas de ordenação, grupos de vagas e linhas de processo>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-configuracao-ranking.png)

O campo das colunas de ordenação é lido conforme o tipo. Número vazio ou que não é número conta como zero, e a parte depois da vírgula se perde ("8,5" conta como 8). Texto é comparado caractere a caractere, e não em ordem alfabética: maiúsculas vêm antes de minúsculas, e letras acentuadas depois das sem acento. Data vazia ou inválida conta como campo inexistente.

O cálculo segue estes passos:

1. Separa as candidaturas que passam pela precondição e as ordena pelas colunas.
2. Percorre as passadas em ordem crescente. Em cada passada, percorre as candidaturas ainda sem posição, na ordem do ranking, e põe cada uma na primeira linha de processo daquela passada, pela Ordem, que ainda tem vaga e cujo seletor ela satisfaz. Uma linha tem vaga enquanto não esgotou as próprias Vagas nem as do grupo. A candidatura que não cabe em nenhuma linha fica para a passada seguinte.
3. Dá a cada candidatura posicionada um número de posição, que continua de uma passada para a outra. Quem entra na segunda passada fica depois de todos os da primeira.
4. Grava em cada candidatura a posição e o nome do seletor, com "/2", "/3" e assim por diante quando a passada não é a primeira.

Candidatos empatados em todas as colunas recebem a mesma posição quando entram pela mesma linha, e a posição seguinte pula tantos números quantos forem eles. Se o empate acontece na última vaga, todos os empatados entram, além das vagas, e o excesso é descontado do grupo na passada seguinte.

Por exemplo, numa configuração com o grupo Geral, de 3 vagas, o grupo PcD, de 1 vaga, a coluna Nota em DESC e as linhas de processo abaixo:

| Ordem | Seletor | Vagas | Grupo | Passada |
|---|---|---|---|---|
| 1 | Ampla concorrência (sem condição) | 2 | Geral | 1 |
| 2 | Cotista | 1 | Geral | 1 |
| 3 | PcD | 1 | PcD | 1 |
| 4 | Ampla concorrência (sem condição) | | Geral | 2 |

Com seis candidatos de notas 100, 90 (cotista), 80 (pessoa com deficiência), 70, 60 e 50, a primeira passada põe os dois primeiros na linha 1, porque ela vem antes da de cotistas e ainda tinha vaga, e o terceiro na linha 3. O de nota 70 não satisfaz os seletores das linhas com vaga e fica para a segunda passada, que lhe dá a vaga do grupo Geral não usada pela linha 2. As posições ficam 1, 2, 3 e 4, com os seletores "Ampla concorrência", "Ampla concorrência", "PcD" e "Ampla concorrência/2". Os candidatos de nota 60 e 50 ficam sem posição.

O ícone de cópia duplica uma configuração com colunas, grupos, processos e precondição, mantendo o mesmo nome. A configuração usada em algum edital não pode ser excluída.

# Criação de edital de seleção

A coordenação ou a secretaria cadastra o edital na página "Editais" do menu "Seleção", pela opção "Criar Edital de Seleção". O edital tem os seguintes campos:

- Nome, Ano e Semestre: o título do edital é o nome seguido do ano e do semestre, como em "Mestrado (2027.1)". É esse título que aparece na página do edital, na inscrição, nos emails e nos relatórios. A lista pública de processos seletivos mostra só o nome.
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
- Fases e Rankings: as fases de avaliação do edital e as classificações calculadas sobre os candidatos. Os rankings estão descritos em [Rankings do edital](#rankings-do-edital).

Cada linha do subformulário Fases tem Fase, escolhida entre as cadastradas na tela de [Fases](#fases), Data de início, Data de fim, Permitir parcial? e Ordem, que dá a sequência em que as candidaturas percorrem as fases. A tela avisa que as datas de fases servem só para controle e não interferem na consolidação. A data de início decide qual fase vem escolhida ao abrir Gerenciar Fases: a última, na ordem, que já começou. "Permitir parcial?" vem marcado e está descrito em [Consolidação de fases](#consolidação-de-fases). A escolha da fase depende do acesso à tela de Fases, que a secretaria não tem.

![<formulário de edital com datas, modelos de formulário e de carta, quantidade de cartas, marcas, dados da matrícula e os subformulários Fases e Rankings>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-edital-formulario.png)

A lista de editais mostra Ano, Semestre, Nome, URL, as três datas, Inscritos (as inscrições já enviadas) e Aberto. A URL é um link para a página pública do edital e, depois da data de fim, vem seguida de "(Fechado)". Cada edital tem os ícones "Gerenciar Fases", "Rankings", "Resumo das Inscrições", "Relatório Completo de Inscrições", "Relatório Completo em .xls" e o de cópia, que cria um edital novo com os mesmos campos, fases e rankings. O Visualizar do edital lista as candidaturas.

![<lista de editais, com um aberto e dois fechados, e os ícones de cada edital>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-editais-lista.png)

# Uso por candidatos

A página pública de inscrições fica em `<endereço do SAPOS>/admissions`, sem login. Ela tem o título "Processos seletivos", diz quantos processos estão abertos e mostra, para cada edital aberto e visível, o nome, o link "Iniciar processo seletivo" e o prazo (a data de fim). Abaixo, a área "Recuperar inscrição em andamento", que abre pelo link "Mostrar", pede o Email e o Código de Identificação e abre a inscrição pelo botão "Buscar". O link "Esqueci meu código de identificação" troca o pedido do código pelo envio dele ao email, e "Usar código de identificação" volta ao pedido. Quando a instalação usa reCAPTCHA, as telas públicas pedem a confirmação dele.

![<página pública Processos seletivos, com um edital aberto e a área Recuperar inscrição em andamento>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-processos-publicos.png)

Em edital com "Fluxo com sessão", a página do edital pede Nome Completo e Email em "Informações básicas" e tem o botão "Iniciar inscrição". O SAPOS envia o código de identificação ao email e mostra "Enviamos o código de identificação para ... Informe-o abaixo para continuar a inscrição.", já com o formulário de recuperação aberto e o email preenchido. Se o email não sai, porque o SAPOS está sem envio de emails ou porque o envio falhou, a página não diz que enviou: avisa que a inscrição foi iniciada e que o código deve ser pedido à secretaria do programa, que o vê nas telas internas. O mesmo vale para a recuperação da inscrição, para a inscrição criada pelo formulário e para a troca de email. Digitado o código, abre o formulário da inscrição. Os links "Recuperar inscrição em andamento" e "Criar nova inscrição" alternam entre as duas partes da página. Em edital sem fluxo com sessão, "Iniciar processo seletivo" leva direto ao formulário.

![<página de um edital com fluxo com sessão, pedindo Nome Completo e Email em Informações básicas>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-inicio-inscricao.png)

O formulário da inscrição traz o título do edital e os campos do modelo de formulário. Quando o edital pede cartas, vem depois a seção "Cartas de Recomendação", com a quantidade mínima e a máxima e, para cada indicação, Email do Indicado, Nome do Indicado e Telefone do Indicado. O email do indicado novo ou alterado tem de ser um endereço válido. Os links "Adicionar carta" e "Remover carta" somem quando a quantidade chega ao máximo ou ao mínimo. O botão de envio diz "Enviar inscrição" na primeira vez e "Modificar inscrição" nas seguintes. Se algo estiver errado, a tela lista os erros sob "Não foi possível prosseguir com a inscrição".

![<seção Cartas de Recomendação do formulário da inscrição, com uma indicação e o link Adicionar carta>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-formulario-cartas.png)

Enviada a inscrição, o SAPOS manda ao candidato o email "Inscrição realizada", com o código e o link da inscrição, e, a cada modificação, o email "Inscrição em processo seletivo alterada". Cada indicação nova recebe o email "Carta de recomendação solicitada", com o link para a carta. Quando o email de uma indicação não pode ser enviado, a inscrição é gravada mesmo assim, e a tela avisa, com o nome e o email do indicado, que o pedido de carta não foi enviado. A indicação continua pendente de envio: o pedido sai na próxima vez que a inscrição for salva, enquanto o edital aceitar modificações. Em edital sem fluxo com sessão, o candidato volta à lista de processos com o aviso de que o código e o link foram enviados ao email.

A página da inscrição tem o bloco "Inscrição", com a situação ("Inscrição em andamento", "Inscrição realizada (aguardando cartas)" enquanto faltam cartas para o mínimo, ou "Inscrição realizada"), o Código de Identificação, o Nome Completo e o Email. Logo abaixo vem o link que a situação permite: "Continuar inscrição", enquanto ela não foi enviada e o período de inscrição está aberto; "Modificar inscrição", até a data limite de edição; ou "Preencher formulário de ..." e "Editar formulário de ...", quando a fase em que a candidatura está tem formulário de candidato (veja [Fases](#fases)). Os blocos seguintes mostram os rankings e os formulários de fase que o candidato pode ver, o bloco "Dados", com as respostas, e o bloco "Cartas de Recomendação", com o nome, o email e o telefone de cada indicado e a situação da carta (Aguardando ou Recebida).

![<página da inscrição vista pelo candidato, com os blocos Inscrição, Dados e Cartas de Recomendação>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-pagina-inscricao.png)

O código de identificação, a recuperação pelo email e a troca de email da inscrição estão descritos no item 3 da [Descrição resumida do processo](#descrição-resumida-do-processo).

# Uso por quem deve enviar carta de recomendação

O indicado recebe o email "Carta de recomendação solicitada", que diz quem pediu a carta e para qual edital e traz um link próprio, sem login. A página "Carta de Recomendação" mostra o candidato ("Preencher carta de recomendação para"), o indicado ("Carta solicitada a") e o processo seletivo, seguidos dos campos do modelo de carta e do botão "Enviar carta". Enviada a carta, o SAPOS volta à lista de processos com "Carta enviada com sucesso!", e a indicação passa a Recebida na página do candidato. O mesmo link reabre a carta com o aviso "Esta carta já foi enviada. O formulário abaixo pode ser usado para atualizá-la.".

![<página Carta de Recomendação aberta pelo link do indicado, com o candidato, o indicado, o processo seletivo e os campos do modelo de carta>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-carta-recomendacao.png)

O link funciona enquanto o edital aceita inscrições ou modificações, até a data limite de edição. Depois disso, ou com um link que não existe, a página avisa que o processo está fechado ou que a carta não existe.

Enquanto a carta não foi enviada, o candidato pode trocar o email do indicado. O SAPOS gera então um link novo e o manda ao endereço novo, e o link antigo deixa de funcionar. Depois de enviada a carta, o candidato não muda mais o email do indicado. Para pedir a carta a outra pessoa, ele remove a indicação e cria outra.

# Candidaturas

A página "Candidaturas" do menu "Seleção" lista as candidaturas de todos os editais, do edital mais recente para o mais antigo e, dentro dele, pelo nome. Administrador, coordenação e secretaria veem todas. O professor vê o menu só quando avalia alguma candidatura, e a lista dele traz as candidaturas em que tem ou teve alguma pendência, de qualquer fase. Ninguém cria candidatura por essa tela.

As colunas são:

- Edital de Seleção, Nome Completo, Email e Data de inscrição.
- Código de Identificação: o código inteiro, ou só o identificador, conforme o item 5 da [Descrição resumida do processo](#descrição-resumida-do-processo).
- Cartas de Recomendação: os nomes dos indicados que já enviaram a carta, entre os três primeiros, seguidos de uma barra e do total de indicações.
- Fase: "Pré-candidatura" enquanto o candidato não enviou o formulário, "Candidatura" depois do envio e antes da primeira fase, ou o nome da fase em que a candidatura está.
- Situação: Aprovado, Reprovado, Cancelado ou Erro, seguida da razão quando há uma, ou "Pendente" quando o próprio usuário tem pendência na fase atual da candidatura. Depois do mapeamento, a situação ganha " - Com aluno" ou " - Com matrícula".

![<lista de candidaturas de dois editais em fases e situações diferentes, com as ações avançadas à mostra>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-candidaturas-lista.png)

A busca tem os campos Edital de Seleção, Fase, Código de Identificação, Nome Completo, Email, Preenchido (o formulário de inscrição foi enviado), Pendência de comitê (alguma pendência ainda aberta na fase atual, de qualquer avaliador), Situação e Mapeamento ("Com aluno", "Com matrícula" e "Com aluno sem matrícula"). Na Situação, "-" encontra as candidaturas sem situação em que o usuário não tem pendência, e "Pendente", as que esperam o próprio usuário. Um trecho do código encontra a candidatura pelo identificador, e o código completo só a encontra quando digitado inteiro.

O Visualizar de uma candidatura mostra os dados, o formulário preenchido, as cartas de recomendação, os resultados das fases, as avaliações dos comitês e os resultados dos rankings. A lista de cartas tem Chave de acesso, Nome do Indicado, Email do Indicado, Telefone do Indicado, Preenchida (Aguardando ou Recebida) e Dados, com as respostas da carta. Para administrador e coordenação, a chave de acesso é um link para a página pública da carta. A secretaria vê a chave como texto, e o avaliador não a vê. Não há ação de reenviar o pedido de carta.

## Avaliação pelos comitês

O avaliador encontra as candidaturas que esperam por ele na tela de Pendências (veja PENDÊNCIAS no [Manual do SAPOS](https://github.com/gems-uff/sapos/wiki/Manual-do-SAPOS#principal)), com o aviso "Essa lista de pendências exibe apenas candidaturas não avaliadas. Para ver a lista completa de candidaturas, acesse Seleção > Candidaturas", e na própria lista de Candidaturas, em que a Situação delas aparece como "Pendente".

O ícone "Editar" de uma candidatura aparece para quem é membro de um comitê da fase atual cuja condição a candidatura satisfaz, enquanto ela está numa fase e não está Aprovado, Reprovado ou Cancelado. A regra vale também para administrador, coordenação e secretaria: fora dos comitês, eles alteram a candidatura só pela edição especial, descrita abaixo.

A tela de edição mostra a fase atual e, quando existem, os alunos já cadastrados que coincidem com o candidato ("Aluno(a) encontrado(a) por CPF", "por email" ou "por CPF e email"), com links para o aluno e as matrículas. Abaixo vem uma seção para cada formulário:

- "Candidatura": o formulário de inscrição e as indicações de carta. O avaliador o altera quando a fase tem "Comitê pode editar candidato?" marcado e, sem a marca, vê as respostas.
- "Carta de ...": uma seção para cada indicação de carta. O avaliador que pode alterar o formulário de inscrição altera também a carta já enviada. A carta que o recomendador ainda não enviou só é preenchida pela edição especial.
- Uma seção para cada formulário das fases já percorridas e da fase atual, com o nome da fase e, entre parênteses, "Compartilhado", "Candidato", "Consolidação" ou o nome do avaliador, no formulário individual. Só as seções da fase atual vêm abertas.

Na fase atual, o avaliador preenche o próprio formulário individual e o compartilhado. O formulário individual dos outros avaliadores só aparece quando a fase tem "Comitê pode ver preenchimento de formulário individual de outros membros" marcado, e não pode ser alterado. O formulário de candidato só é alterado pelo avaliador quando a fase tem "Comitê pode editar candidato?".

![<tela de edição da candidatura vista por um avaliador, com o formulário de inscrição, os formulários individuais dos outros membros e o próprio formulário individual a preencher>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-candidatura-avaliacao.png)

Ao salvar, o SAPOS envia juntos todos os formulários que a tela deixou o avaliador alterar e confere cada um. Se todos passam, as pendências correspondentes passam a "Realizado", e a candidatura sai da lista de Pendências do avaliador. Se algum falha, nada é marcado, e a tela aponta o erro.

## Edição de candidaturas

As ações de gestão de cada candidatura ficam escondidas atrás do ícone "Avançado", na linha da candidatura, ou do link "Exibir ações avançadas", no topo da lista, que as mostra em todas as linhas. São elas "Excluir", para administrador e coordenação, e "Cancelar candidatura", "Desfazer última consolidação" e "Editar especial", para administrador, coordenação e secretaria. Desfazer depende de "Equipe pode desfazer consolidação" marcado no edital e está descrita em [Consolidação de fases](#consolidação-de-fases).

"Editar especial" é a edição total da candidatura e depende de "Equipe pode editar" marcado no edital. Ela vale para a candidatura em qualquer fase e situação, inclusive a pré-candidatura e a já consolidada, e deixa alterar todos os formulários: a inscrição, as cartas, os formulários de todas as fases já percorridas e os resultados dos rankings. Cada formulário traz, em vermelho, a caixa "Habilitar formulário nesta submissão", que vem desmarcada e deixa os campos dele desabilitados. Ao salvar, só os formulários com a caixa marcada são gravados e conferidos, e só eles resolvem pendências. A formação removida de um formulário volta a aparecer enquanto a caixa dele está desmarcada, porque a remoção não será gravada; marcada a caixa, ela some de novo. Pela edição especial, a equipe também preenche a carta que o recomendador ainda não enviou. O resultado de ranking alterado aqui é substituído no próximo cálculo do ranking.

![<edição especial de uma candidatura, com a caixa Habilitar formulário nesta submissão desmarcada e os campos desabilitados>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-editar-especial.png)

O email da candidatura só muda pela edição especial. Fora dela, a tela mostra o email como texto, e o campo sincronizado com ele fica somente leitura, com a dica "O e-mail da candidatura só é alterado por quem tem a edição total da candidatura.". Quando ele muda, o código de identificação é renovado, mantendo os seis primeiros caracteres, e o candidato recebe no endereço novo a mensagem de inscrição alterada, com o código novo. Quando muda o email de uma indicação cuja carta ainda não foi enviada, o recomendador recebe no endereço novo o pedido de carta com um link novo, e o antigo deixa de funcionar. O email da indicação cuja carta já foi enviada não muda. A indicação que a equipe acrescenta não gera email nesse momento: o pedido sai quando o candidato enviar a inscrição de novo. A correção que a equipe faz no nome, no email ou no telefone de uma indicação passa também para os campos da carta sincronizados com eles. Corrigir o email da candidatura cancela a troca de email que o candidato tenha pedido e ainda não confirmado.

"Cancelar candidatura" pede confirmação ("Você tem certeza que deseja cancelar a candidatura?") e põe a candidatura na situação Cancelado, sem mudar a fase, as pendências nem os formulários. A candidatura cancelada deixa de oferecer "Editar" aos avaliadores e continua aceitando a edição especial. O cancelamento só se desfaz por "Desfazer última consolidação".

# Consolidação de fases

A consolidação fecha uma fase: decide, para cada candidatura, se ela segue para a próxima fase, continua na mesma ou é reprovada. Ela começa pelo ícone "Gerenciar Fases" da lista de editais, que abre a página do edital com:

- Fase: "Candidatura" e as fases do edital, cada uma com o número de candidaturas nela. Vem escolhida a fase atual do edital, pelas datas de início.
- Mostrar alterações: com a marca, o resultado da consolidação aparece numa página própria.
- Para cada fase, as quantidades por situação e "Pronto(s) para consolidação", que conta as candidaturas sem situação e sem pendência aberta, e a área "Candidaturas", com a lista das candidaturas da fase. Nessa lista, a Situação diz o que falta a cada candidatura, como em "Pendente: Compartilhado, Candidato" seguido dos nomes dos avaliadores que não enviaram o formulário individual, ou "Pronto para consolidação".
- Uma linha para cada tipo de pendência que a fase tem: "Formulário não preenchido", em Candidatura, e "Pendência individual de comitê", "Pendência compartilhada de comitê", "Pendência de candidato" e "Com comitê incompleto", nas fases. Cada linha escolhe o que fazer com as candidaturas que têm aquela pendência: "Manter na fase" (o valor inicial), "Consolidar mesmo assim", "Reprovar candidatura na fase" ou "Cancelar candidatura".
- O botão "Consolidar fase".

![<Gerenciar Fases de um edital na fase de avaliação, com a linha de pendência individual, as quantidades por situação e a lista das candidaturas da fase>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-gerenciar-fases.png)

A consolidação alcança as candidaturas da fase escolhida que ainda não foram consolidadas, isto é, sem situação ou na situação Erro. As que têm pendência seguem a escolha da linha correspondente. Reprovar e cancelar mudam só a situação, sem passar pela consolidação, e "Manter na fase" as deixa como estão. As demais são consolidadas como descrito em [Fases](#fases). Na consolidação de "Candidatura", toda inscrição enviada é aprovada. As candidaturas aprovadas passam à fase seguinte do edital, sem situação, e ganham as pendências dela. A aprovada que não encontra comitê que a avalie passa mesmo assim e entra no bloco "Comitê incompleto". Se a condição de algum comitê citar campo inexistente, a candidatura fica na situação Erro, na fase anterior. Na última fase do edital, a candidatura aprovada fica Aprovado nessa fase.

O resultado tem o título "Consolidação da fase: ..." e se divide em blocos: "Erros na consolidação", com o aviso "Verifique o formulário de homologação da fase" e o motivo de cada erro, "Comitê incompleto", com o aviso "Nenhum comitê satisfaz condições para avaliar os seguintes candidatos", "Continuaram na mesma fase", "Reprovados", "Cancelados" e "Aprovados", cada um com o número de candidaturas. Sem "Mostrar alterações", a página fecha e uma mensagem reúne esses números. Com a marca, cada bloco traz, recolhida atrás do link "Mostrar", a tabela das candidaturas, com Código de Identificação, Nome Completo e Email.

![<resultado da consolidação da fase Candidatura com Mostrar alterações marcado, com a tabela das candidaturas aprovadas>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-resultado-consolidacao.png)

A consolidação de uma fase do edital com "Permitir parcial?" desmarcado é recusada, antes de qualquer mudança, nos seguintes casos:

- o edital ainda está aberto ("Consolidação não-parcial impedida: edital ainda está aberto e novos candidatos podem se inscrever");
- alguma inscrição enviada ainda não foi consolidada em Candidatura, ou alguma candidatura de fase anterior ainda está sem situação ou em Erro ("... candidatos não consolidados na fase anterior ...");
- alguma candidatura com pendência nesta fase ficaria em "Manter na fase" ("... candidatos com pendencias nesta fase ...").

A consolidação de "Candidatura" não tem essa trava. Os rankings do edital marcados para a fase são calculados na mesma consolidação (veja [Rankings do edital](#rankings-do-edital)).

## Desfazer última consolidação

A ação "Desfazer última consolidação", entre as ações avançadas da lista de Candidaturas, vale para administrador, coordenação e secretaria quando o edital tem "Equipe pode desfazer consolidação" marcado. Ela pede confirmação ("Você tem certeza que deseja desfazer a última consolidação do candidato? Algumas operações podem não ser reversíveis") e age conforme a situação:

- Aprovado, Reprovado ou Cancelado: a candidatura fica na fase em que está, sem situação.
- Sem situação ou em Erro, como a candidatura aprovada que já passou à fase seguinte: ela volta para a fase anterior, ou para Candidatura.

Nos dois casos, o SAPOS apaga as pendências ainda abertas da fase em que a candidatura estava e o resultado de consolidação da fase em que ela fica, e refaz as pendências dessa fase. As pendências já realizadas e as avaliações enviadas continuam gravadas. A mensagem final diz "Fase alterada para ..." com o nome da fase. Os emails enviados pela consolidação não voltam atrás, e os rankings não são recalculados.

# Rankings do edital

O subformulário Rankings do edital diz quais configurações de ranking (veja [Configurações de Ranking e Seletor de Ranking](#configurações-de-ranking-e-seletor-de-ranking)) o edital usa. Cada linha tem Ordem, Configuração de Ranking e "Calcular durante consolidação de fase", que tem de ser uma das fases do edital ("Fase deve fazer parte de edital"). A Ordem é a sequência em que os rankings da mesma fase são calculados, e um ranking pode usar a posição e o seletor de um ranking anterior.

O ranking com fase marcada é calculado na consolidação dessa fase, depois que as candidaturas recebem a nova situação e antes que as aprovadas passem à fase seguinte. A precondição enxerga, então, a situação recém-gravada. Antes de consolidar qualquer candidatura, o SAPOS confere os grupos de vagas dos rankings da fase, e um grupo inexistente impede a consolidação inteira. A consolidação de "Candidatura" não calcula ranking.

O ícone "Rankings" da lista de editais abre uma página com a lista "Ranking", das configurações do edital, e o botão "Calcular ranking". O cálculo grava os resultados e mostra uma tabela com Código de Identificação, Nome Completo, Email, Posição e Seletor das candidaturas posicionadas, na ordem das colunas de ordenação, que nem sempre é a da posição. Um erro aparece na lista de editais como "Erro ao calcular ranking: ..." seguido do motivo, como `Campo "Nota" usado em Coluna de Ranking não existe`. Se o cálculo falha, os resultados anteriores ficam como estavam.

![<resultado do cálculo de um ranking na lista de editais, com posição e seletor de cada candidatura>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-rankings-edital.png)

Cada cálculo substitui o anterior: a candidatura que não é mais posicionada perde a posição e o seletor que tinha. Editais que usam a mesma configuração têm resultados independentes.

# Mapeamento para aluno e matrícula

A ação "Mapear para estudante/matrícula" da lista de Candidaturas cria ou atualiza o aluno e a matrícula a partir da candidatura. Ela vale para administrador, coordenação e secretaria, em candidatura de qualquer situação.

Na primeira vez, a página "Mapeamento de ..." mostra, em "Associar aluno(a)", os alunos já cadastrados que coincidem com a candidatura ("Encontrado(a) por CPF", "por email" ou "por CPF e email", com as matrículas de cada um ou "Sem matrícula") e a opção "Novo aluno". A comparação por CPF só acontece quando o formulário de inscrição tem um Campo de Aluno de CPF, e ignora pontos, traço e espaços. A de email ignora maiúsculas e espaços. A caixa "Não criar matrícula" deixa o mapeamento só no aluno. O botão "Abrir formulário de mapeamento" leva ao passo seguinte, que é também o primeiro quando a candidatura já tem aluno.

![<página Mapeamento de uma candidatura com um aluno encontrado por CPF e email>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-mapeamento.png)

O formulário de mapeamento tem duas áreas. A primeira, "Criar novo aluno", "Associar aluno existente" ou "Editar aluno associado", traz os campos do cadastro de alunos. A segunda, "Criar nova matrícula" ou "Editar matrícula associada", traz os do cadastro de matrículas. Quando o aluno é novo ou acaba de ser associado, os campos vêm preenchidos com as respostas da candidatura:

- cada Campo de Aluno do formulário de inscrição, dos formulários das fases e dos rankings preenche o atributo do aluno que ele indica, e resposta vazia não apaga o que o aluno já tem;
- o nome e o email vêm do Campo de Aluno de Nome e de Email, ou, na falta deles, do campo sincronizado, ou do nome e do email da candidatura;
- Residência\* e Naturalidade\* são procurados nas cidades, estados e países cadastrados, Logradouro\* vira o endereço, e Cursos\* acrescenta ao aluno os cursos encontrados no cadastro;
- a matrícula nova recebe o Nível da matrícula, o Tipo da matrícula e a Data de admissão da matrícula do edital, quando preenchidos, e o número de matrícula do campo da candidatura indicado em "Campo de número da matrícula". Se a candidatura não tem esse campo, o SAPOS avisa "Campo de número da matrícula definido no edital não encontrado em candidato".

O preenchimento é uma sugestão, e o que se grava ao clicar em "Salvar" é o que estiver no formulário. As mudanças que ele faz num aluno existente ficam registradas nas Observações do aluno, sob "Candidatura" e o nome e o identificador do candidato, com o valor anterior de cada atributo ("Nome da mãe alterado. Valor anterior: ...") e as cidades, estados, países e cursos não encontrados. O aluno e a matrícula são gravados com as mesmas conferências e os mesmos efeitos do cadastro pelas telas de alunos e matrículas, como a criação do usuário do aluno quando o tipo de matrícula tem "Com usuário" (veja MATRÍCULAS no [Manual do SAPOS](https://github.com/gems-uff/sapos/wiki/Manual-do-SAPOS)). Depois do mapeamento, a Situação da candidatura passa a terminar em " - Com aluno" ou " - Com matrícula".

# Relatórios de inscrições

A lista de editais oferece três relatórios para cada edital, para administrador, coordenação e secretaria:

- "Resumo das Inscrições", em PDF: o título "Inscrições para" e o título do edital, as datas de início e de encerramento, o total de inscritos e uma tabela com uma linha por candidatura e as colunas dos grupos marcados "No resumo".
- "Relatório Completo de Inscrições", em PDF: o mesmo cabeçalho e uma página por candidatura, com todas as seções.
- "Relatório Completo em .xls", em planilha: uma linha por candidatura e uma coluna por campo. Na configuração padrão, os títulos das seções ficam numa linha acima dos cabeçalhos.

![<Resumo das Inscrições de um edital, em PDF, com as datas, o total de inscritos e uma linha por candidatura>](https://github.com/gems-uff/sapos/blob/main/wiki/selecao-relatorio-resumo.png)

Entram nos relatórios as candidaturas que enviaram o formulário de inscrição. Elas vêm ordenadas pelo primeiro ranking do edital e, em seguida, pelo nome. As que não têm os campos de ordenação vão para o fim. Arquivos enviados aparecem como links. A mesma tabela aparece no Visualizar do edital.

Sem configuração, os relatórios têm, nesta ordem, as seções Principal (Código de Identificação, Nome Completo e Email), Carta Principal (Recomendações solicitadas e Recomendações preenchidas, quando o edital pede cartas), uma por ranking, uma por formulário de cada fase, da última para a primeira, Candidato (os campos do formulário de inscrição) e uma por indicação de carta (Nome do Indicado, Email do Indicado, Telefone do Indicado e os campos do modelo de carta). Ficam de fora os campos sincronizados, os grupos e os campos HTML, e a seção sem nenhum valor some.

O link "Configurar relatórios", no topo da lista de editais, muda essa composição. O formulário tem:

- Consolidação: um modelo de consolidação calculado só para o relatório, que vira a seção "Consolidação do Relatório".
- Identificador de grupo: como o título de cada seção aparece na planilha e na tabela, "Título mesclado", "Coluna" (uma coluna com o título antes das colunas da seção) ou "Nenhum".
- Condição de seleção: só as candidaturas que a satisfazem entram nos relatórios.
- Grupos de campos: as seções, cada uma com Ordem, Tipo (Principal, Carta Principal, Principal (sem identificar candidato), Candidato, Carta, Fase, Fase sem comitês, Fase (última para a primeira), Fase sem comitês (última para a primeira), Ranking ou Consolidação do Relatório), Formato no PDF (Lista ou Tabela), No resumo e Colunas. Em Colunas, a operação "Incluir" mostra só as colunas listadas, na ordem dada, e "Excluir" mostra todas menos as listadas.
- Ordenar por: as colunas de ordenação, cada uma com Nome e Ordem ASC ou DESC. Vazio, vale a ordem do primeiro ranking do edital.

O botão "Usar configuração" guarda a configuração para o usuário até o fim da sessão de login, e ela passa a valer para os relatórios e para o Visualizar de todos os editais. Enquanto ela vale, a lista de editais mostra o aviso "Usando relatório customizado. A customização escolhida pode não ser compatível com todos os editais. Clique aqui para desativar", e clicar no aviso, ou em "Resetar" no formulário, volta à composição padrão.

