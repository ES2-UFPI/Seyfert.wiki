# Criando o Projeto Spring
Entrar no site do spring initializr para a criação do projeto

- **groupId**: o ID do grupo que desenvolveu o projeto. Por convenção, o valor desse campo é o domínio da instituição invertido. Exemplos: **com.andgomes**, **br.com.suaempresa**.
- **artifactId**: o ID do projeto. Exemplos: **simple-project**, **my-java-project**.
- **version**: a versão atual do projeto. Exemplos: **1.0-SNAPSHOT**(significa “versão 1.0 em desenvolvimento”), **2.4.2**.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5a803109-a8de-46f8-b95e-e6c34f10c075/Untitled.png)

Vamos escolher as informações do projeto, gerenciador de dependência, o Maven e usando Java 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1b364689-682b-43ac-af2a-9b9a09351bfe/Untitled.png)

Escolhe as dependências do projeto. Explicar sobre cada dependência 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/81330cb6-13cf-48cf-9f53-63a5f58c1091/Untitled.png)

Clica em Generate

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/28042766-8ba8-4126-ab6a-30a599dfc8d5/Untitled.png)

Com o arquivo baixado você

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e76d8299-21db-46cc-9d9f-615c631cc82c/Untitled.png)

Extrair o arquivo, na pasta de sua preferência, eu escolhi  C:\tutoriais

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cfbce3d4-0d41-473b-8548-0af7ef176ac9/Untitled.png)

Esse é o projeto aberto no vscode, com sua estrutura de páginas 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d48092e5-316b-48bc-a891-4c202d23e63a/Untitled.png)

Esse é o arquivo principal da aplicação 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7c76b512-c4bf-49d1-898b-fdb3b0b3ca18/Untitled.png)

Esse é um dos arquivos de configuração. É o arquivo que é carregado automaticamente quando chamamos o comando `spring-boot:run`no terminal que vamos testar logo, logo.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/878a6d13-148d-45f8-8698-598feb8d383d/Untitled.png)

Colocando as informações do h2 database

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/16ae9f1c-556f-4fe0-a65c-fae823699028/Untitled.png)

Abre o terminal na raiz do projeto e executa o comando `mvn spring-boot:run`

Certifique-se que o maven está realmente instalado em sua máquina

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/216db15f-bc7b-4835-bc0e-5157af5e0915/Untitled.png)

Servidor startado podemos acessar [[localhost](http://localhost/)](http://localhost) na porta que definimos.

o caminho fica mais ou menos assim [`http://localhost:8080/h2-console`](http://localhost:8080/h2-console)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4e4963eb-3c73-4837-ad43-1c4d1d8bfd5e/Untitled.png)

Acessando o navegador temos a seguinte tela

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/81c99b8b-897c-4add-9aa0-8767cc4a777c/Untitled.png)

Vamos colocar o nome do banco que definimos como `db-exemplo01`

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b33daee7-fb3b-4e29-aa10-55052e1573e5/Untitled.png)

Ao acessar temos essa tela aqui 

Iniciando o desenvolvimento do projeto 

Começamos limpando as pastas e criando as nossas

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d494e18c-14fa-49cc-b055-b33553b4344e/Untitled.png)

Criamos então um pacote dentro de domain para guardar os nosso modelos 

e em seguida criamos a classe Aluno com os seguintes atributos.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8f4d3c4a-e4f4-434c-9bbb-b41c337357c8/Untitled.png)

Se rodarmos o projeto novamente e atualizarmos a pagina podemos ver que a classe aluno foi persistida 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9dd2e215-6c4d-4929-81c4-4c082dbe76ae/Untitled.png)

Agora criamos nossa classe de repository a classe seguindo o nome do pacote AlunoRepository

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7708cb72-1027-4a32-9efb-04846c613d01/Untitled.png)

Agora criamos o pacote form e criamos o AlunoForm

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7962af17-92b0-4381-92cb-c3e848e0b251/Untitled.png)

Agora criamos nosso AlunoService

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c5cbc7b2-2242-40f5-b642-a12c568fa199/Untitled.png)

Agora vamos criar nosso controller que irá salvar nosso Aluno

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4387ab27-f8e5-4b3a-9438-e35c1bfe1953/Untitled.png)

Com o servidor startado

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0ab18aaf-b7ef-4f17-b906-6a143ad905b1/Untitled.png)

Se olharmos o banco estamos sem registro

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b9bffde0-8ac2-43bb-9086-106009dbd290/Untitled.png)

Vamos fazer um teste pelo Insomnia, clicando em Send

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e2a38f96-010b-41c2-ab86-c384876db58d/Untitled.png)

Ao clica em send esperamos cadastrar um Aluno na API

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/593907ff-5fef-4619-8ef4-87c709c66748/Untitled.png)

A resposta que tivemos foi de sucesso ao criar o Aluno na base de dados

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ce53d266-7414-463b-8ca4-5d9cc0f538fe/Untitled.png)

Se olharmos no banco temos um registro salvo

Agora vamos criar um endpoint para listar os Alunos por nome

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1d4926c7-f97e-4bfa-b1ee-8469af33c4c6/Untitled.png)

Criamos no repository um método atráves de query méthods que busca na entidade Aluno, através do atributo nome o que conter o nome passado ignorando letra maiúsculas e minúsculas.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/19bfed76-d532-46ce-bdcf-d1d8b40d83a4/Untitled.png)

Criamos o método no service 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1cb836fb-6e5a-490a-b5d6-7fecd276e8fe/Untitled.png)

Criamos o método no controller para receber os parâmetros da requisição na qual o nome passado vem pelo parâmetro query da aplicação. @PageableDefault define um objeto de paginação de resultados com valores default para paginação de resultados

Se olharmos a base de dados temos 4 registros de Alunos

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bdcae3f9-b3e9-43d1-b1cc-6e469291eed3/Untitled.png)

Fazendo uma busca e passarmos Math conseguimos o Aluno Matheus Webber

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6d950e05-cd75-4a7b-b17d-717a4962a607/Untitled.png)

Agora vamos buscar por mat 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/00a1b2e8-4f1c-49f1-8501-f8419ccddb82/Untitled.png)

Vamos agora atualizar o Aluno

Vamos criar o método no service de Aluno

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bbbbc4bb-6095-4c20-ac09-31de10e27688/Untitled.png)

Recebe dois parâmetros um form e o id do aluno.

Atualizo o objeto e e save e liberar, ou seja, a entidade que cuida de todo o ciclo de vida da entidades vai atualizar e vai liberar a entidade, a partir desse momento a entidade não é mais gerenciada pelo manager

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0735405d-eb60-401c-aaf7-106ddf20fdf0/Untitled.png)

Método no controller fica dessa forma, esperando um form pelo Body da requisição e um id passado pelo path variable 

Testando o endpoint

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/75598f85-9e3f-4211-bc29-f3baf40eee50/Untitled.png)

Vamos mudar o nome do Mateus Felipe para Felipe Santiago

Se fizermos o Send temos a seguinte resposta

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/286e5630-6e71-428f-b678-baf54f1d3723/Untitled.png)

Se buscarmos agora por Mat novamente, temos apenas 1 Matheus

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1d65151a-9a2c-4402-bba2-972ca30e2dc3/Untitled.png)

Se buscarmos agora por Felipe temos apenas 1 Felipe agora

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/480fcc89-f987-434b-b8d1-7e36c4a44e59/Untitled.png)

# Instalando o MySql



# Instalando o Maven
