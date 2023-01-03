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
## Camada Presentation

![Detalhamento da Camada de Apresentação](https://user-images.githubusercontent.com/88343716/210439083-6d068c6d-b8a0-4a67-8150-71201948084b.png)

A camada de apresentação é subdividida em seis módulos: Base, Paciente, Médico, Auditor, Chat e Consulta. Esses módulos estão contidos na visualização principal, formando o básico necessário para a interação do usuário com o sistema.

O módulo Base é subdividido em três partes: navegação, filtragem e busca.

O módulo Paciente é subdividido em três partes: informações, solicitações e configurações de perfil.

O módulo Médico é subdividido em quatro partes: faturamento, informações, solicitações e configurações de perfil.

O módulo Auditor é subdividido em duas partes: auditoria médica e informações.

O módulo Chat é subdividido em duas partes: contatos e conversas.

O módulo Consulta é subdividido em quatro partes: solicitação, proposta, cadastro de consulta e pagamento.

# Diagrama de implantação

# Definição Tecnológica