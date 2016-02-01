## **1.	Introdução**

O Sistema Splarch foi desenvolvido com o objetivo de documentar **DSSAs (Domain-Specific Software Architecture)**, ou seja, a arquitetura de _software_ especifica do domínio, de modo que o usuário cadastre os produtos que deverão conter em determinada arquitetura. Esse procedimento poderá ser realizado antes da implementação do software ou após, possibilitando assim, uma avaliação e validação consistente do processo de desenvolvimento.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              

## **2.	Usuários do Sistema**
O sistema contém diferentes tipos de usuários, cada um possui acesso a diversas funcionalidades que estarão disponíveis de acordo com o seu perfil, podendo ele ser um usuário do tipo administrador tendo livre acesso livre a todas as funcionalidades do _software_ ou um usuário secundário que terá acesso aos recursos do programa de acordo o seu cargo/função no projeto.

## **3. Login**
Para ter acesso às funcionalidades do sistema, é necessário que o usuário possua seus dados de acesso, sendo eles o _username_ e o _password_, que deverão ser digitados nos campos correspondentes, conforme a imagem abaixo:

![Figura 1](http://imageshack.com/a/img922/5884/2Rl7Px.png)

Caso um dos campos seja digitado incorretamente, uma mensagem de erro aparecerá na tela.
## **4. Tela Home**

Após efetuar o _login_, você terá acesso à tela inicial do sistema, contendo todos os recursos disponíveis ao seu tipo de usuário.
Na canto superior da tela existem três opções(_Tour_, _FAQ_ , e _Other Options_) e logo abaixo temos quatro blocos principais _(Architecture, Auth, Requirement e Scoping)_ compostos de diversas funcionalidades que serão apresentadas ao longo deste manual.

![Figura 2](http://imageshack.com/a/img921/8708/b8TYdx.png)

## **5. Menu Tour**

Este Menu proporciona ao usuário a possibilidade de navegar pelas funcionalidades que o sistema oferece. Veja a abaixo:

![Figura 3](http://imageshack.com/a/img922/7084/MTEyKf.png)

## **6. Menu FAQ**

No menu FAQ é possível ver todas as perguntas frequentes que foram cadastradas no sistema, elas são agrupadas por tópicos. A figura abaixo ilustra esta tela.

![FAQ](http://imageshack.com/a/img922/7285/fZNjDa.png)

## **7. Menu Other Options**

Este menu é composto por duas opções : _Auth_ e FAQ.

![Figura 4](http://imageshack.com/a/img922/5991/LMqWil.png)


## **7.1 Menu Auth**
No menu _Auth_ é possível realizar o cadastro de novos Grupos ou Usuários para o sistema.

![Figura 5](http://imageshack.com/a/img922/3337/eFw6Fh.png)

## **7.1.2 Cadastrar ou Alterar Group**

Para cadastrar um novo grupo, no submenu denominado **Group** clique na opção **Add** para adicionar ou **Change** para alterar um grupo, você será direcionado para a janela ilustrada na figura abaixo.

![Figura 6](http://imageshack.com/a/img924/6982/QPHunu.png)

No campo **Name** digite o nome que deseja para o grupo, em seguida escolha as permissões que deseja atribuir para o mesmo. Dê um clique duplo sobre a função desejada ou clique em **Choose all** para permitir o acesso total ao sistema.  No menu **Chosen Permissions** aparecerá todas as permissões atribuídas ao grupo. Para removê-las individualmente selecione-a e em seguida clique em **Delete**, caso queira remover todas as permissões, a opção é o **Remove All**.

## **7.1.2 Cadastrar ou Alterar User**

Para cadastrar um novo usuário, no submenu denominado **User** clique na opção **Add** para adicionar ou **Change** para alterar um usuário, você será direcionado para a janela ilustrada na figura abaixo:

![Figura 7](http://imageshack.com/a/img924/3051/ZqY7hG.png)

No campo **Name** digite o nome que deseja para o usuário, em **Password** digite uma senha, em **Password Confirmation** repita a senha. Clique em **Save** para ser direcionado para as telas ilustradas nas figuras abaixo e continuar o cadastro.
O próximo passo é incluir informações adicionais sobre o usuário, selecionar o grupo ao qual ele fará parte ou apenas determinar permissões específicas para o mesmo. Dê um clique duplo sobre a função desejada ou clique em **Choose all** para permitir o acesso total ao sistema.  No menu **Chosen Permissions** aparecerá todas as permissões atribuídas ao usuário. Para removê-las individualmente selecione-a e em seguida clique em **Delete**, caso queira remover todas as permissões a opção é o **Remove All**. Este procedimento é ilustrado na figura abaixo:

![Figura 8](http://imageshack.com/a/img921/3489/g9IAYW.png)

## **7.2 Menu FAQ Options**

No menu FAQ Options é possível realizar o cadastro de Perguntas Frequentes ou Tópicos para agrupa-las. A figura abaixo trás a ilustração deste menu:

![Figura 9](http://imageshack.com/a/img921/3065/sGKmCj.png)

## **7.2.1 Cadastrar ou Alterar Frequent Asked Question**

Para cadastrar uma nova Pergunta Frequente, no submenu denominado **Frequently Asked Questions** clique na opção **Add** para adicionar ou **Change** para alterar, você será direcionado para a janela ilustrada na figura abaixo.

![Figura 10](http://imageshack.com/a/img923/5388/pOem1T.png)

No campo **Question** digite a pergunta desejada, em **Answer** a resposta para a mesma, em **Topic** a classifique de acordo o seu tema, em **Slug** digite uma espécie de palavra chave para a questão, em **Status** defina o seu status, em **Sort order** defina a sua ordem de classificação, em **Created on** defina a data e hora de criação, em **Updated on** a data e hora da alteração, se for o caso, em **Created by** selecione o autor, em **Updated by** selecione o responsável pela atualização. Depois clique em **Save**.

## **7.2.2 Cadastrar ou Alterar Topics**

Para cadastrar um novo Tópico, no submenu denominado **Topics** clique na opção **Add** para adicionar ou **Change** para alterar, você será direcionado para a janela ilustrada na figura abaixo.

![Figura 11](http://imageshack.com/a/img922/5721/EFfbAY.png)

No campo **Name** digite o nome do tópico, em **Slug** digite uma espécie de palavra chave para aquele tópico, em **Sort order** defina a sua ordem de classificação. Depois clique em **Save**.

## **8. Menu Architecture**
No menu Architecture (Figura abaixo) é possível adicionar  ou alterar _APIs, DSSAs, Quality Scenarios, Referencess,  Scenario Details e  Technologies_. Todas essas opções serão detalhadas nos próximos tópicos.

![Figura 12](http://imageshack.com/a/img924/3417/eGRsD0.png)

## 8.1. Cadastrar, Alterar ou Remover _APIs_
Para adicionar uma _API_ clique sobre a opção denominada **APIs** no menu ilustrado na figura do tópico 6. Você será direcionado para a tela a seguir:

![Figura 13](http://imageshack.com/a/img922/1530/elVaBy.png)

No campo **Name** digite um nome para a _API_, em **Version** informe a versão e em **Specification** faça um breve descrição sobre a mesma. Depois clique em **Save**.
Você será direcionado para a tela ilustrada na figura abaixo, onde será exibida todas as _APIs_ cadastras até o momento.
Para deletar uma _API_, selecione-a e em seguida, no menu **Action** selecione a opção **Delete selected API**, feito isso, basta confirmar a exclusão na  próxima tela clicando em **Yes, I’m sure**.

![Figura 14](http://imageshack.com/a/img924/9604/9vnZMC.png)

## 8.2. Cadastrar, Alterar ou Remover um _DSSA_

Para adicionar um _DSSA_ clique sobre a opção denominada **DSSAs** no menu ilustrado na figura do tópico 8. Você será direcionado para a tela ilustrada na seguinte imagem:

![Figura 15](http://imageshack.com/a/img923/5743/OwujLM.png)

No campo **Name** digite um nome para o _DSSA_, em **Description** uma breve descrição, em **References** selecione as referências disponíveis que deseja adicionar ou cadastre uma nova clicando sobre o ícone verde, em **Technology** selecione as tecnologias disponíveis ou cadastre uma nova clicando sobre o ícone verde, em **Scenarios** selecione os cenários disponíveis que deseja adicionar ou cadastre um novo clicando sobre o ícone verde. Caso não preencha todos os campos, uma mensagem de erro será apresentada.

## **8.3. Cadastrar, Alterar ou Remover Quality Scenario Document**

Para adicionar um Quality Scenario Document clique sobre a opção denominada **Quality Scenario Documents** no menu ilustrado na figura do tópico 8. Você será direcionado para a tela ilustrada abaixo.

![Figura 16](http://imageshack.com/a/img924/9227/A4dl66.png)

No campo **Introduction** faça uma breve introdução, em **References** clique sobre as referências desejadas para adiciona-las . Para adicionar todas as referências  disponíveis clique em **Choose all** ou cadastre uma nova clicando sobre o ícone verde. Para removê-las individualmente, selecione-a e em seguida clique na setinha que aponta para a esquerda, caso queira remover todas, a opção é o **Remove All**. Em **Quality scenarios** clique sobre cenários desejados para adiciona-los . Para adicionar todos os cenários disponíveis clique em **Choose all** ou cadastre um novo clicando sobre o ícone verde. Para removê-los individualmente, selecione-o e em seguida clique na setinha que aponta para a esquerda, caso queira remover todos, a opção é o **Remove All**. Depois clique em **Save**.

## **8.4. Cadastrar, Alterar ou Remover Quality Scenario**

Para adicionar um _Quality Scenario_ clique sobre a opção denominada **Quality Scenarios** no menu ilustrado na figura do tópico 8. Você será direcionado para a tela ilustrada na figura abaixo:

![Figura 17](http://imageshack.com/a/img922/598/NCX0Jp.png)

No campo **Name** digite o nome do cenário, em **Nf requirement**  selecione os requisitos disponíveis que farão parte do cenário que esta sendo criado ou cadastre um novo clicando sobre o ícone verde. No campo **Scenario** selecione os cenários disponíveis ou cadastre um novo clicando sobre o ícone verde. Depois clique em **Save**.

## **8.5. Cadastrar, Alterar ou Remover _Reference_**

Para adicionar uma _Reference_ clique sobre a opção denominada **References** no menu ilustrado na figura do tópico 8.  Você será direcionado para a tela ilustrada na próxima figura:

![Figura 18](http://imageshack.com/a/img923/8898/eQ7sAE.png)

No campo **Title** digite o título da obra a ser adicionada, em **Author** o nome do  autor do mesmo e em **Description** uma breve descrição a cerca do material. Em **Publisher** a editora, em **Pages** o número de páginas da obra,  em **Number** o número de edição, em **Year** o ano da edição, em **Volume** o volume ou tomo do mesmo. Depois clique em **Save**.

## 8.6. Cadastrar, Alterar ou Remover _Technologys_

Para adicionar uma _Technology_ clique sobre a opção denominada **Technologys** no menu ilustrado na figura do tópico 8.  Você será direcionado para a tela ilustrada na figura abaixo.

![Figura 19](http://imageshack.com/a/img924/4383/qxj2OJ.png)

No campo **API** clique sobre as _APIs_ desejadas para adiciona-las à tecnologia que esta sendo criada. Para adicionar todas as _APIs_ disponíveis clique em **Choose all** ou cadastre uma nova clicando sobre o ícone verde. 
Para removê-las da _Technology_ individualmente, selecione-a e em seguida clique na setinha que aponta para a esquerda, caso queira remover todas, a opção é o **Remove All**. Depois clique em **Save**.

## **8.7. Cadastrar, Alterar ou Remover um _Scenario Detail_**

Para adicionar um _Scenario Detail_ clique sobre a opção denominada **Scenario Details** no menu ilustrado na figura do tópico 8.  Você será direcionado para a tela ilustrada na figura abaixo:

![Figura 20](http://imageshack.com/a/img924/89/aOgntP.png)

No campo **Name**  digite o nome, em **Stimulus** digite o estimulo do cenário, em **Response** digite os responsáveis pelo mesmo, em **Strategy** descreva a estratégia que será adotada, em **Feature** selecione as _features_ disponíveis para o cenário ou cadastre uma nova clicando sobre o ícone verde, em **Nf requirement**  selecione os requisitos disponíveis que farão parte do cenário ou cadastre um novo clicando sobre o ícone verde. Depois clique em **Save**.

## **9. Menu Requirement**

No menu **Requirement** (Figura abaixo) é possível realizar o cadastro de requisitos e de casos de uso.
![Figura 21](http://imageshack.com/a/img923/566/pkPof8.png)

## **9.1. Cadastrar, Alterar ou Remover _Requeriments_**

No campo **Name** digite o nome do requisito, em **Description** faça uma breve descrição, em **Status** defina o estado em que o mesmo se encontra, em **Requirement type** defina o seu tipo, em **Priority** defina o seu nível de prioridade/importância e em **Observation** adicione possíveis observações inerentes àquele requisito. Em **Related Features**  é possível relacionar este _requerement_ com as _features_ do projeto, para isto, basta clicar em **Add another Related Feature** e selecionar as _features_ disponíveis ou clicar no ícone verde para adicionar uma nova. Este processo é ilustrado abaixo:

![Figura 22](http://imageshack.com/a/img923/2807/Dpu5Pm.png)

## **9.2. Cadastrar, Alterar ou Remover _Use Cases_**

No campo **Name** digite o nome do _Use case_,em **Description** faça uma breve descrição, em **Owner** selecione os atores envolvidos com o mesmo ou clique no ícone verde para adicionar um novo. Para adicionar todos os atores disponíveis clique em **Choose all**. Para removê-los do caso de uso individualmente, selecione-o, e em seguida clique na setinha que aponta para a esquerda, caso queira remover todos a opção é o **Remove All**. 
Em **Feature** selecione as _features_ disponíveis ou clique no ícone verde para adicionar uma nova. Para adicionar todas as _features_ disponíveis clique em **Choose all**. Caso queira remover todas a opção é o **Remove All**. Depois clique em **Save**.
No próximo passo, em **Pre-Condition** descreva as condições prévias para o caso de uso. Em **Main Steps** descreva os passos principais do mesmo, e em **Secondary Steps**, os passos secundários. A figura abaixo ilustra este processo:

![Figura 23](http://imageshack.com/a/img924/9571/8vNvFM.png)

## **10. Menu Scoping**
No menu **Scoping** (Figura abaixo)  é possível realizar o cadastro de _Feature Binding Times, Glossaries, Products_ e _Projects_.

![Figura 24](http://imageshack.com/a/img922/6111/2sos85.png)

## **10.1. Cadastrar, Alterar ou Remover _Feature Binding Times_**

No campo **Name** digite um nome para a _Feature Binding Times_, em **Description** faça uma descrição para a mesma. Em seguida, clique em **Save** para salvar. Este processo é ilustrado na imagem abaixo:

![Figura 25](http://imageshack.com/a/img923/1623/f809Fe.png)

## **10.2. Cadastrar, Alterar ou Remover _Features_**

No campo **Name** digite o nome da  _Feature_, em **Description** faça uma breve descrição, em **Type** defina o seu tipo, em  **Variability** selecione uma classificação para a mesma, em **Binding time** selecione uma _Binding_ disponível ou clique no ícone verde para adicionar uma nova, em **Parent** selecione um entre as opções disponíveis ou clique no ícone verde para adicionar outra, em **Glossary** selecione as palavras desejadas. Para adicionar todas clique em **Choose all**. Para removê-los individualmente selecione-a, e em seguida clique na setinha que aponta para a esquerda, caso queira remover todas a opção é o **Remove All**. A figura abaixo ilustra este processo:

![Figura 26](http://imageshack.com/a/img923/1623/f809Fe.png)

## **10.3. Cadastrar, Alterar ou Remover _Glossary_**

No campo **Term** digite o termo e em **Definition** descreva a definição do mesmo. Depois, clique em **Save**. A figura abaixo ilustra este processo:

![Figura 27](http://imageshack.com/a/img921/6176/DIfI0b.png)

## **10.4. Cadastrar, Alterar ou Remover _Products_**

No campo **Name** digite o nome do produto , em **Description** faça uma descrição para ele. Em **Feature** selecione as _features_ disponíveis. Depois clique em **Save**. Este processo é ilustrado na abaixo:

![Figura 28](http://imageshack.com/a/img924/3918/03uIDb.png)

## **10.5. Cadastrar, Alterar ou Remover _Projects_**

No campo **Name** digite o nome do _Project_ , em **Description** faça a sua descrição.  No campo **Product** clique sobre os produtos que deseja para adicionar. Para adicionar todos clique em **Choose all** ou cadastre um novo clicando sobre o ícone verde. Para removê-los do projeto individualmente, selecione-o, e  clique na setinha que aponta para a esquerda, caso queira remover todos a opção é o **Remove All**. A figura abaixo ilustra este processo:

![Figura 29](http://imageshack.com/a/img921/9201/Kvzg0g.png)