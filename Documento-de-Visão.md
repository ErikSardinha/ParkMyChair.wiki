 # ParkChair

## Histórico de Revisão
 
| Data | Versão | Descrição | Autor(er) |
| ---- | ------ | --------- | --------- |
| 21/02/2018 | 1 | Tema, Objetivo e sistema no geral definido | Erik S. Sardinha |
|  |  |  | Henrique Velardo |
|  |  |  | John Lennon |
|  |  |  | Sabrinna Delgado |
|  |  |  |  Thales Adulis   |
|  |  |  |  Milton Leonardo |
 
## Documento de Visão
 
### 1. Objetivo do Documento
Este documento apresenta uma solução de software para o projeto ParkChair, solicitado pelo cliente Solange Barros, apresentando os problemas a serem solucionados, as necessidades dos principais envolvidos, o alcance do projeto e as funcionalidades esperadas do sistema.
#### 1.1.   Objetivos
Aplicar os conhecimentos aprendidos desenvolvidos ao longo do curso, assim, colocando em prática as teorias elaboradas e estudadas para o desenvolvimento deste trabalho que, tem como objetivo assistencializar pessoas com dificuldades motoras e/ou passageiros com necessidades especiais a estacionarem seus veículos, mostrando a eles locais cujos quais disponibilizam vagas especiais para deficientes. 
#### 1.2.   Abrangência do Projeto
O projeto tem como principal objetivo, abranger a área de acessibilidade para as pessoas com necessidades especiais que precisam da vagas especiais( conhecidas como vagas para deficientes).
O projeto almeja  trazer uma ferramenta de busca eficiente para vagas especiais, diretamente integrado com o sistema de mapas da google.
Como produto do projeto, teremos um aplicativo para acesso remoto e um site colaborativo para envio de novas localidades.  

### 2.  Descrição do Problema
O problema
Pessoas com necessidades especiais têm dificuldades em encontrar vagas acessíveis.
Afeta
Todos que tem o direito e precisam fazer o uso da vaga especial por algum motivo
O impacto deste problema é
Falta de informações sobre a disponibilidade das vagas para pessoas com necessidades especiais. Dificuldade de acesso a locais devido a falta de vagas.
Uma solução ideal permitiria 
Ter a informação antes de sair de casa se haverá vagas acessíveis.
Ter informação sobre vagas em sua região.
 
### 3.  Partes Envolvidas
#### 3.1.   Resumo dos Envolvidos 
| Nome | Descrição | Responsabilidade |
| ---- | --------- | ---------------- |
| Provedor | Empresa responsável pela hospedagem do site | Assegurar a acessibilidade do site |
| Servidor | Empresa responsável pela hospedagem do banco de dados | Assegurar que  os dados possam ser acessados remotamente. Assegurar integridade dos dados |
| Google Maps | Dona da API que será utilizada para geolocalização | Fornecer o serviço de localização |
#### 3.2.   Resumo dos Usuários
| Nome | Descrição | Responsabilidade | Envolvido | 
| ---- | --------- | ---------------- | --------- |
| Pessoas que utilizam das vagas especiais | Representa todos que utilizam do aplicativo para objetivos próprios | * Perceber e reportar erros, tanto de  software quanto de integridade | Pessoa que vai utilizar do software para localizar as vagas |
| Comerciantes | Representam os usuários que fornecem dados de seus respectivos comércios que possuem vagas | * Fornecer a quantidade de vagas no seu estabelecimento. * Atualizar a disponibilidade das vagas para o momento | Dono de comércios que queiram colocar seus respectivos estabelecimentos em evidência e ajudar os usuários comuns |

### 4. Descrição da Solução Proposta
 A solução é de registar através de ambiente colaborativo, a existência de vagas acessíveis à pessoas com dificuldades de locomoção, para que essa informação esteja disponível para os usuários.
 A solução anterior seria ligar previamente ao estabelecimento  para perguntas sobre a disponibilidade.

### 5. Funcionalidades
| Funcionalidade | Ator | Descrição |
| -------------- | ---- | --------- |
| Buscar vaga mais próxima | Usuário | Através da localização do usuário ele mapeia as áreas próximas e procurar vagas cadastradas por perto |
| Buscar vaga por região | Usuário | Mostra as regiões da cidade, e quando uma delas é selecionada, mostra uma lista com as vagas cadastradas naquela região |
| Enviar vaga | Usuário | O sistema deverá possibilitar ao usuário reportar uma vaga para  visualização/inclusão/alteração/exclusão | 
| Reportar status da Vaga | Usuário | O sistema deverá permitir ao usuário dizer se a vaga está disponível ou não para uso |
| Manter perfil cadastral | Usuário | O usuário deve poder incluir/alterar/consultar/excluir |
### 6. Restrições do Projeto
* Sistema operacional: Android.
* Prazo de desenvolvimento: 2 meses.
* O projeto tem a premissa de suprir a falta de informação quanto a existência para pessoas com deficiência motora.
 
### 7. Outros Requisitos
#### 7.1. Padrões Aplicáveis
**Modelos:**
* Scrum

**Normas:**
* ISO 9126
* ISO 9241

**Plataforma:**
* Android
* Web

**Comunicação:**
* TCP/IP

#### 7.2.   Requisitos do Sistema
* Permitir incluir, alterar, consultar e excluir o cadastro de um novo usuário.
* Permitir o cadastro de novas vagas.
* Permitir que o usuário pesquise as vagas próximas a localidade dele.
* Permitir que o usuário consulte as vagas em cada região da cidade.
* Permitir que os usuários informem que estão utilizando a vaga.
* Permitir que os usuários reportem qualquer mudança em determinada vaga.	     
#### 7.3.   Requisitos de Desempenho
* Suportar o acesso de múltiplos usuários ao mesmo tempo
* Armazenar no banco de dados, localidades com vagas especiais
* Mostrar onde estão as vagas especiais e, sua disponibilidade
* A aplicação deve operar em sistemas android.
* Memória RAM necessária: 512MB
* Conexão com a internet
* As interações com vagas como alterações, inclusões e exclusões de vagas devem ser restritas somente aos cadastrados.

### 8. Protótipos
| Login | Cadastro | Confirmar Cadastro |
| ----- | -------- | ------------------ |
|  |  |  |

| Inicial | Vaga Comercial | Vaga Comum |
| ------- | -------------- | ---------- |
|  |  |  |

| Menu | Enviar Vaga | Confirmar Vaga |
| ---- | ----------- | -------------- |
|  |  |  |

| Pesquisa por proximidade | Pesquisa por endereço | Pesquisa por Zona |
| ------------------------ | --------------------- | ----------------- |
|  |  |  |

| Resultado por proximidade |  Resultado por endereço | Resultado por Zona |
| ------------------------- | ----------------------- | ------------------ |
|  |  |  |