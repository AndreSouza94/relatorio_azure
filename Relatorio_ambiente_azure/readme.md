Relatório de Configuração de Ambiente na Azure e Implementação de Funcionalidades
1. Criação do Ambiente na Azure

Primeiramente, criamos o ambiente na Azure, utilizando a plataforma para provisionamento de recursos em nuvem.

Criação de um Resource Group: Criamos um Resource Group na Azure, denominado azure_sql, e dentro dele configuramos um Azure SQL - Single Database.

Criação do Banco de Dados e Servidor: Definimos o nome do banco de dados e, em seguida, criamos um servidor de banco de dados. Para garantir a segurança, configuramos um usuário e uma senha forte para o acesso ao banco.

2. Criação de uma Conta de Armazenamento (Storage Account)

Após a criação do banco de dados, configuramos uma Storage Account na Azure para armazenamento dos dados.

Armazenamento de Credenciais: Salvamos as informações essenciais, como usuário, senha, SQL User, SQL Server e os dados relacionados ao Blob Storage no arquivo .env.

Configuração do Container: Aprendemos a criar e verificar o nome do container dentro da conta de armazenamento, e garantimos que as configurações estivessem corretas para facilitar o acesso aos dados.

3. Configuração do Banco de Dados e Criação da Tabela de Produtos

Conexão com o Banco de Dados: Acessamos o banco de dados criado na Azure e configuramos a conexão utilizando a string de conexão. Para isso, foi necessário obter o SQL Server e o Server Database na seção Connection Strings, e depois adicionar essas informações ao arquivo .env para garantir que a configuração estivesse correta.

Configuração de Firewall: Através do painel Overview, configuramos o acesso ao banco, liberando a conexão pública da internet e adicionando o endereço IP do cliente para permitir o login e acesso ao banco de dados.

Criação da Tabela de Produtos: Criamos a tabela de produtos no banco de dados, conforme necessário para o projeto.

4. Integração com o Streamlit para Interface Web

Aprendemos a utilizar o Streamlit, uma ferramenta poderosa para criação de interfaces web com Python, facilitando o uso de HTML e CSS. A implementação seguiu os seguintes passos:

Importação de Bibliotecas: No arquivo Python, importamos as bibliotecas essenciais para o funcionamento da aplicação, como:

streamlit

azure.storage.blob

pymssql

uuid

json

os

Construção da Interface: Criamos os componentes básicos da interface, como labels, inputs e botões, para que os usuários possam interagir com o sistema de forma simples e intuitiva.

Instalação das Dependências: Para garantir que todas as bibliotecas necessárias estivessem instaladas corretamente, utilizamos o comando:

pip install -r requirements.txt

Execução Local: Após a instalação, executamos o serviço localmente com o comando:

streamlit run main.py

Isso iniciou a aplicação e gerou a interface web local, pronta para interação.

5. Implementação do Salvamento de Imagens no Blob Storage

Como parte da funcionalidade do projeto, implementamos o salvamento de imagens no Blob Storage da Azure.

Função de Upload: Criamos uma função específica para realizar o upload de imagens para o Blob Storage, utilizando a biblioteca azure.storage.blob.

Conexão com o Banco de Dados: Estabelecemos a conexão com o banco de dados e configuramos os campos necessários para garantir que os dados das imagens fossem corretamente armazenados e recuperados.

Ajustes Finais: Realizamos ajustes nos campos do banco de dados e na interface para garantir que estivessem de acordo com a tabela criada, permitindo o fluxo contínuo de dados e imagens.

Esse fluxo permitiu configurar com sucesso o ambiente na Azure, integrar o banco de dados e o Blob Storage com o Streamlit, além de implementar o processo de upload de imagens de forma eficiente.