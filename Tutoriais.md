# Vídeos
Tutoriais em vídeo disponíveis:

# Páginas
Instalando o MySql
Instalando o maven
Criando o projeto Spring

# Instalando o Maven
![image](https://user-images.githubusercontent.com/88343716/212414505-ad0a0bd7-773d-4a7c-bc43-9a3c8539eb96.png)

Link: [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi) 

Verifica o Java

![image](https://user-images.githubusercontent.com/88343716/212414531-2d468e08-3875-4e2a-a132-512853c2f6a5.png)

Baixa o Binary zip

![image](https://user-images.githubusercontent.com/88343716/212414550-7bf27a24-9e65-4f4b-b147-1d0d825a2a9c.png)

Colocar a pasta em algum lugar que queira de preferência na pasta raiz no windows pode ser na C:

![image](https://user-images.githubusercontent.com/88343716/212414569-a3a5ef95-3f3d-4922-b4c5-febc841c8b29.png)

Busca variaveis de ambiente

![image](https://user-images.githubusercontent.com/88343716/212414584-7529a064-f0fb-4a55-a276-4953fed552f3.png)

Clica em variaveis de ambiente 

![image](https://user-images.githubusercontent.com/88343716/212414603-6f4173dd-165d-4a9d-b0dc-a3cf066646a5.png)

Clica em Novo

![image](https://user-images.githubusercontent.com/88343716/212414619-b4e68612-66c5-4434-a8b8-1898231f5bcb.png)

Adiciona o nome e o valor da variável

![image](https://user-images.githubusercontent.com/88343716/212414634-e7d6054a-a8e1-482e-be55-4ddf72f97209.png)

Duplo click no path

![image](https://user-images.githubusercontent.com/88343716/212414664-b5fada2b-fe88-4423-adb7-30b27f4ea482.png)

Click em novo e adiciona o mesmo caminho do maven adicionando \bin

exemplo C:\apache-maven-3.8.5\bin

Click em Ok

Volta clickando em Ok em todas as telas 

![image](https://user-images.githubusercontent.com/88343716/212414685-781acf92-2f27-4c3b-a824-034895333544.png)

Abre outro terminal e se tiver feito tudo da forma correta

![image](https://user-images.githubusercontent.com/88343716/212414698-1ac419d3-af0b-4eb8-9eeb-ec0c52b66e83.png)

Digite mvn -version e o maven vai está funcionando.

Caso não tenha funcionado é preciso revise os passo, principalmente o passo das variáveis de ambiente

# Criando o Projeto Spring
![image](https://user-images.githubusercontent.com/88343716/212412406-3ec99bbd-621d-421f-a16a-ad91323c5048.png)

Entrar no site do spring initializr para a criação do projeto

- **groupId**: o ID do grupo que desenvolveu o projeto. Por convenção, o valor desse campo é o domínio da instituição invertido. Exemplos: **com.andgomes**, **br.com.suaempresa**.
- **artifactId**: o ID do projeto. Exemplos: **simple-project**, **my-java-project**.
- **version**: a versão atual do projeto. Exemplos: **1.0-SNAPSHOT**(significa “versão 1.0 em desenvolvimento”), **2.4.2**.

![image](https://user-images.githubusercontent.com/88343716/212412424-b24f44b5-2f2b-43ca-be55-6ed0e71bd2de.png)

Vamos escolher as informações do projeto, gerenciador de dependência, o Maven e usando Java 

![image](https://user-images.githubusercontent.com/88343716/212412442-7af92842-c346-407f-b973-ba342887c140.png)

Escolhe as dependências do projeto. Explicar sobre cada dependência 

![image](https://user-images.githubusercontent.com/88343716/212412628-05a4e6ac-655c-4e10-99f2-db3dd69ff03b.png)

Clica em Generate

![image](https://user-images.githubusercontent.com/88343716/212412597-37828042-8df6-4d94-ac94-6f59050e9baf.png)

Com o arquivo baixado você

![image](https://user-images.githubusercontent.com/88343716/212412562-c0702b55-ff45-4ce9-a958-3dbef0cad315.png)

Extrair o arquivo, na pasta de sua preferência, eu escolhi  C:\tutoriais

![image](https://user-images.githubusercontent.com/88343716/212412649-7e24efe8-54da-49cf-a7ca-e90609a390d8.png)

Esse é o projeto aberto no vscode, com sua estrutura de páginas 

![image](https://user-images.githubusercontent.com/88343716/212412668-cc27720a-a57c-4ccd-8c18-5ac519b90a96.png)

Esse é o arquivo principal da aplicação 

![image](https://user-images.githubusercontent.com/88343716/212412687-2067e592-16da-43a9-8a5c-e926b1f14922.png)

Esse é um dos arquivos de configuração. É o arquivo que é carregado automaticamente quando chamamos o comando `spring-boot:run`no terminal que vamos testar logo, logo.

![image](https://user-images.githubusercontent.com/88343716/212412709-9e9720a5-e0bf-4ca9-bf29-4939f9e2fb24.png)

Colocando as informações do h2 database

![image](https://user-images.githubusercontent.com/88343716/212412732-7c909ff2-a87f-438c-b594-63981433a457.png)

Abre o terminal na raiz do projeto e executa o comando `mvn spring-boot:run`

Certifique-se que o maven está realmente instalado em sua máquina

![image](https://user-images.githubusercontent.com/88343716/212412799-e5dfcf84-1f00-4014-993e-4eb9a2df6fa1.png)

Servidor startado podemos acessar [[localhost](http://localhost/)](http://localhost) na porta que definimos.

o caminho fica mais ou menos assim [`http://localhost:8080/h2-console`](http://localhost:8080/h2-console)

![image](https://user-images.githubusercontent.com/88343716/212412983-de093515-fa6b-402b-b187-fe9e7bc63532.png)

Acessando o navegador temos a seguinte tela

![image](https://user-images.githubusercontent.com/88343716/212413016-221118d6-ae5e-4f97-9193-1548002eebe2.png)

Vamos colocar o nome do banco que definimos como `db-exemplo01`

![image](https://user-images.githubusercontent.com/88343716/212413043-f526756a-1b09-45d7-b006-42a8153af096.png)

Ao acessar temos essa tela aqui 

Iniciando o desenvolvimento do projeto 

Começamos limpando as pastas e criando as nossas

![image](https://user-images.githubusercontent.com/88343716/212413071-39f2ac87-0dd2-4f86-86fb-4036218d56e7.png)

Criamos então um pacote dentro de domain para guardar os nosso modelos 

e em seguida criamos a classe Aluno com os seguintes atributos.

![image](https://user-images.githubusercontent.com/88343716/212413114-6f48a8b9-6b32-499f-8d28-314448356181.png)

Se rodarmos o projeto novamente e atualizarmos a pagina podemos ver que a classe aluno foi persistida 

![image](https://user-images.githubusercontent.com/88343716/212413156-c5f70217-e4ae-4caa-b3e7-368c1f790e48.png)

Agora criamos nossa classe de repository a classe seguindo o nome do pacote AlunoRepository

![image](https://user-images.githubusercontent.com/88343716/212413214-24bc6198-cc75-4fba-87e4-6f613c25612e.png)

Agora criamos o pacote form e criamos o AlunoForm

![image](https://user-images.githubusercontent.com/88343716/212413267-0deded74-b534-43bd-888e-8c630155da04.png)

Agora criamos nosso AlunoService

![image](https://user-images.githubusercontent.com/88343716/212413298-d8d10a59-6213-402f-ac6f-62649a48291b.png)

Agora vamos criar nosso controller que irá salvar nosso Aluno

![image](https://user-images.githubusercontent.com/88343716/212413404-d873168d-2684-4ba0-90d7-c6e240d05f0a.png)

Com o servidor startado

![image](https://user-images.githubusercontent.com/88343716/212413418-ff7ee602-0de8-406b-9de7-fbccb7be206d.png)

Se olharmos o banco estamos sem registro

![image](https://user-images.githubusercontent.com/88343716/212413435-0ee9e6e0-2de1-4d96-80c2-ed7e6a94483e.png)

Vamos fazer um teste pelo Insomnia, clicando em Send

![image](https://user-images.githubusercontent.com/88343716/212413451-59095940-60db-4362-a6e9-0bb9a6bf687b.png)

Ao clica em send esperamos cadastrar um Aluno na API

![image](https://user-images.githubusercontent.com/88343716/212413470-062163bd-84bd-4b5a-9a17-6a466c6aab40.png)

A resposta que tivemos foi de sucesso ao criar o Aluno na base de dados

![image](https://user-images.githubusercontent.com/88343716/212413486-6e3c70ab-323f-48d8-aab8-8febad2fc190.png)

Se olharmos no banco temos um registro salvo

Agora vamos criar um endpoint para listar os Alunos por nome

![image](https://user-images.githubusercontent.com/88343716/212413502-86c08c62-835c-4e8a-8243-f109895db906.png)

Criamos no repository um método atráves de query méthods que busca na entidade Aluno, através do atributo nome o que conter o nome passado ignorando letra maiúsculas e minúsculas.

![image](https://user-images.githubusercontent.com/88343716/212413523-69f5d94e-4cdb-49ad-959b-e29672e90b60.png)

Criamos o método no service 

![image](https://user-images.githubusercontent.com/88343716/212413544-b19f592f-e749-46b9-885f-9e65e3bc42c4.png)

Criamos o método no controller para receber os parâmetros da requisição na qual o nome passado vem pelo parâmetro query da aplicação. @PageableDefault define um objeto de paginação de resultados com valores default para paginação de resultados

Se olharmos a base de dados temos 4 registros de Alunos

![image](https://user-images.githubusercontent.com/88343716/212413571-c7e06405-de20-4846-b036-39f980cefa23.png)

Fazendo uma busca e passarmos Math conseguimos o Aluno Matheus Webber

![image](https://user-images.githubusercontent.com/88343716/212413596-83a29b93-28c7-4d0d-97c4-c01132f7a69d.png)

Agora vamos buscar por mat 

![image](https://user-images.githubusercontent.com/88343716/212413626-75a2f3f1-b1d6-424f-896d-795bcaae3d9c.png)

Vamos agora atualizar o Aluno

Vamos criar o método no service de Aluno

![image](https://user-images.githubusercontent.com/88343716/212413665-94cf8142-fb11-4885-8510-7e6b9f94e728.png)

Recebe dois parâmetros um form e o id do aluno.

Atualizo o objeto e e save e liberar, ou seja, a entidade que cuida de todo o ciclo de vida da entidades vai atualizar e vai liberar a entidade, a partir desse momento a entidade não é mais gerenciada pelo manager

![image](https://user-images.githubusercontent.com/88343716/212413691-a688e52d-d023-41a6-a84b-5210c5481ab4.png)

Método no controller fica dessa forma, esperando um form pelo Body da requisição e um id passado pelo path variable 

Testando o endpoint

![image](https://user-images.githubusercontent.com/88343716/212413734-bb3e8b40-831a-4563-aa9f-9493a388f6b1.png)

Vamos mudar o nome do Mateus Felipe para Felipe Santiago

Se fizermos o Send temos a seguinte resposta

![image](https://user-images.githubusercontent.com/88343716/212413758-0bac1e83-11d7-45a2-9e3b-dc9bba87c99e.png)

Se buscarmos agora por Mat novamente, temos apenas 1 Matheus

![image](https://user-images.githubusercontent.com/88343716/212413790-8ff9006c-920f-4d7b-a544-cd425c066feb.png)

Se buscarmos agora por Felipe temos apenas 1 Felipe agora

![image](https://user-images.githubusercontent.com/88343716/212413837-5d7bebe1-5be2-41e5-a351-0212bbb780f0.png)