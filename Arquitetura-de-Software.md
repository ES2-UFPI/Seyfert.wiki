# Visão Geral

Para a construção do sistema será utilizada uma arquitetura baseada em camadas, utilizando um padrão com quatro camadas: presentation, controller, service e domain. 

A camada presentation é a camada mais elevada e será responsável por conter a parte de front-end da aplicação, que interage com o cliente. Ela será responsável por apresentar os dados da aplicação buscando facilitar o entendimento do usuário e permitir que o usuário interaja com o sistema

A camada controller, assim nomeada na arquitetura, diz respeito a camada responsável de ser a ponte entre a camada de presentation e a camada de negócio que será explicada adiante. Na abordagem escolhida para o backend,  de API Rest, a camada controller é a responsável pela definição de endpoints, bem como validações prévias de forms que chegam através de métodos POST, além de prover funcionalidades extras de interceptors para validação de autenticação e devolução de respostas customizadas, ao invés de exceptions.

A camada service, assim nomeada na arquitetura, tem a responsabilidade de ser a camada de lógica/negócio, ou seja, nessa camada que estão as devidas regras de negócio dos sistemas. Regras essas que são divididas nos módulos internos de cada service que compõe a camada de service. Nela são feitas validações mais profundas, criação de entidades, aplicação de consultas externas e junção dos demais módulos de sua camada, seja por injeção de dependência, ou qualquer outra dependência que um módulo service possa ter com outro. Em resumo, é a camada que faz, além da ponte entre controller e domain, a ligação com serviços externos.

A camada domain, por sua vez, é a camada núcleo na qual a aplicação baseia-se, como o próprio nome já diz, é o domínio da aplicação em seus termos práticos e sentido semântico. É nessa camada que ficam todos os modelos/entidades, bem como seus relacionamentos. Além disso, essa camada, no padrão escolhido, é a camada que agrega o que muitas arquiteturas chamam de camada de dados, ou persistência, ou seja, nela estão contidos os mecanismos de persistência de dados, recuperação e manipulação de dados relacionados aos modelos/entidades do domínio da aplicação.

OBS: A camada de dados mencionada não tem um detalhamento mais específico por ser uma componente da camada domain, além de utilizarmos mecanismos que independem do meio persistido, tendo o mesmo comportamento para diferentes tipos de armazenamento.

![Visão Geral do Sistema](https://user-images.githubusercontent.com/88343716/210438456-eccc2112-45f9-4e92-a6fb-cc7ccbcfacc3.png)

A comunicação entre os módulos deve ser de acordo com o padrão normalmente utilizado, ou seja, a comunicação deve acontecer apenas entre camadas adjacentes (camada n com as camadas n-1 e n+1). Qualquer outra comunicação entre módulos fora desse padrão deve ser evitada, devido aos riscos que essa quebra do padrão representa para o desenvolvimento da aplicação.

# Detalhamento dos módulos
## Camada de Apresentação (Presentation)

![Detalhamento da Camada de Apresentação](https://user-images.githubusercontent.com/88343716/210439083-6d068c6d-b8a0-4a67-8150-71201948084b.png)

A camada de apresentação é subdividida em seis módulos: Base, Paciente, Médico, Auditor, Chat e Consulta. Esses módulos estão contidos na visualização principal, formando o básico necessário para a interação do usuário com o sistema.

### Módulos da Camada de Apresentação

O módulo Base é subdividido em três partes: navegação, filtragem e busca.

O módulo Paciente é subdividido em três partes: informações, solicitações e configurações de perfil.

O módulo Médico é subdividido em quatro partes: faturamento, informações, solicitações e configurações de perfil.

O módulo Auditor é subdividido em duas partes: auditoria médica e informações.

O módulo Chat é subdividido em duas partes: contatos e conversas.

O módulo Consulta é subdividido em quatro partes: solicitação, proposta, cadastro de consulta e pagamento.

## Camada de Serviço (Controller)

![Detalhamento da Camada de Serviço](https://user-images.githubusercontent.com/88343716/210439400-dc82eabd-a356-43d1-84af-231f2e93de19.png)

### Módulos da camada de Serviço

Premissa: No modelo adotado em camadas, além do backend seguir o padrão de API Rest, os módulos da camada de controller executam basicamente os mesmos comportamentos para diferentes services aos que se relacionam. Em síntese, cada módulo dessa camada de controller disponibiliza endpoints que fazem sentido ao domínio de cada entidade, e respondem semanticamente aos métodos HTTP.

Partindo da premissa evidenciada acima, pegamos dois exemplos de módulos dessa camada:

**Módulo MEDICO** - terá suas aplicações básicas de criação, listagem, atualização e um endpoint para auditoria, validação manual de informações, ou seja, um endpoint para validação do cadastro médico. Porém, no domínio do médico não faz sentido, pelo menos não em princípio, um endpoint dessa camada para excluir um médico. 

**Módulo PROPOSTA** - por sua vez, além dos métodos de criação, listagem, atualização, faz sentido ter um endpoint que permita excluir um proposta feita sem muitos prejuízos para a aplicação.

## Camada de Lógica (Service)

![Detalhamento da Camada de Negócio](https://user-images.githubusercontent.com/88343716/210439962-159096ab-bb12-4278-81dd-c557fc5de2e4.png)

### Módulos da camada de Lógica

A camada de service, nomeada pelo padrão, é a camada responsável parte lógica/negócio da aplicação. Ou seja, nessa camada estão todos o módulos que correspondem aos services de cada modelo/entidade da aplicação, fazendo manipulações de acordo com a regra de negócio estabelecida.

Partindo disso, podemos pegar como exemplo dois módulos dessa camada:

**Módulo PAGAMENTO** - que tem como responsabilidade funcionalidades relacionadas com a parte de pagamento da aplicação, responsável por “ligar” a plataforma e os meios de pagamento necessários. Tais responsabilidades podem não ter uma um controller especifico que chame, ou seja, a camada de lógica tem comportamentos que seguem a regra de negócio da aplicação e não apenas chamados de camadas superiores.

## Camada de Domínio (Domain)

![Detalhamento da Camada de Domain](https://user-images.githubusercontent.com/88343716/210440109-1ab73331-e181-4080-a103-aef0ef6d8669.png)

### Módulos da camada de Domínio

Essa camada é a responsável por agrupar todos os modelos/entidades da aplicação, garantindo sua ligação semântica de sentido, além de englobar a camada de persistência, oferecendo para camada superior, no caso a service, mecanismos para persistência e recuperação de dados relacionados aos modelos/entidades do domínio da aplicação.

# Diagrama de implantação

![Diagrama de Implantação do Sistema](https://user-images.githubusercontent.com/88343716/210440199-7392330e-6549-4abe-aa62-42eeb349f334.png)

## Detalhamento da Implantação

A implantação possui três componentes diferentes, o dispositivo cliente, o servidor de aplicação e o servidor de banco de dados.

O dispositivo cliente possui a camada de apresentação (presentation) e será responsável por executar o front-end e permitir a interação do usuário com a plataforma, ele irá se comunicar diretamente com o servidor de aplicação.

O servidor de aplicação possui as camadas de serviço (controller), lógica (service) e domínio (domain), ele é responsável por manter a lógica e as regras de negócio. E se comunica tanto com a camada de banco de dados quanto com os dispositivo  de clientes, seja ela mobile, web ou qualquer outra que tenha acesso da API do servidor de aplicação.

O servidor de banco de dados da aplicação irá garantir a persistência de dados, permitindo que esses dados possam ser lidos, alterados, removidos e adicionados, ele se comunica apenas com o servidor de aplicação, atendendo às requisições que são feitas ao banco de dados.

# Padrões de Projeto

Para a criação da plataforma foi pensando o seguintes padrões de projeto, de acordo com a finalidade de cada padrão e a necessidade previamente identificada para o desenvolvimento.

O seguintes padrões serão adotados:

**Adapter** - Que tem como premissa base do padrão a extensão de uma classe e a sua substituição, na reescrita de métodos, fazendo com que o cliente não precise saber ou mudar caso a classe mude. Nesse cenário, o padrão foi pensado para ser utilizado na parte de pagamentos da plataforma, abstraindo a classe que de fato implementará a ligação entre a plataforma e o meio de pagamento.

**Factory** - Que tem com premissa base do padrão “fabricar” um objeto de acordo com os parâmetros passados. Desde que esses objetos sigam uma interface definida. Esse padrão permite que o código que instancia os objetos seja separado do código que cria os objetos, de forma a respeita o Single Responsability Principle. Nesse contexto, o padrão foi pensado em ser utilizado na plataforma na parte de notificações, que seguirão uma interface única, mas terão comportamentos e objetos que podem ser diferentes de acordo com tipo.

**Specification** - Esse padrão tem como premissa a possibilidade de recombinar encadeando regras de negocio através de lógica booleana. Foi pensado por fazer parte nativamente dos mecanismos de JPA do Java, no qual podemos usado o padrão para montar queries que serão usados nas requisições de banco de dados.

# Definição Tecnológica

| ÁREA DE IMPLANTAÇÃO  | TECNOLOGIA | LINGUAGEM |
| ------------- | ------------- | ------------- |
| Cliente | NextJS | JavaScript |
| Aplicação - API | Spring Boot | Java |
| Base de Dados | MySQL | SQL |

## Ferramentas que podem ser utilizadas:

**VSCode**, **Eclipse** ou **Intellij** como IDE de desenvolvimento.

**Insomnia** ou **Postman** para testes de endpoints com requisição HTTP.

**PHPMyAdmin**, **MySQLWorkBench** ou **DBeaver** para visualização do banco de dados.

## Serviços que podem ser utilizados:

**Heroku**: para implantação da aplicação de API

**Vercel**: para implantação da aplicação  front-end WEB

