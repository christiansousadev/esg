# Projeto ESG

## Sobre o Projeto
Este é um sistema desenvolvido em **PHP** utilizando o framework **CodeIgniter 3**. O projeto conta com autenticação baseada na biblioteca **Ion Auth** e integração com o **Firebase** para funcionalidades de notificações Push.

## Tecnologias Utilizadas
* **Backend:** PHP (CodeIgniter 3)
* **Banco de Dados:** MySQL
* **Autenticação:** Ion Auth
* **Frontend:** HTML, CSS, JavaScript (via diretório assets)
* **Integração:** Firebase

## Requisitos
* Servidor Web (Apache/Nginx - Ex: XAMPP, WAMP, Laragon)
* PHP >= 5.6 (Recomendado 7.x para o CodeIgniter 3)
* MySQL / MariaDB

## Como Configurar Localmente (Ambiente de Desenvolvimento)

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
   cd esg
   ```

2. **Banco de Dados:**
   * Crie um banco de dados no seu MySQL (o padrão utilizado pelo projeto é `esg`).
   * Caso não possua um dump completo do banco do projeto, as tabelas de autenticação (Ion Auth) podem ser geradas importando o arquivo disponível em `application/sql/ion_auth.sql`.
   * Acesse o arquivo `application/config/database.php` e configure as credenciais do seu banco de dados:
     ```php
     'hostname' => 'localhost',
     'username' => 'root',       // Seu usuário do MySQL
     'password' => '',           // Sua senha do MySQL
     'database' => 'esg',        // Nome do banco de dados
     ```

3. **Configuração da Aplicação (Opcional):**
   * A URL base da aplicação (`base_url`) já está configurada dinamicamente no arquivo `application/config/constants.php` através da constante `APP_URL`. Não é necessário alterar manualmente no `config.php`.
   * Para utilizar os recursos do Firebase, edite o arquivo `firebase-config.js` na raiz do projeto e substitua os valores marcados com "xxxx" pelas credenciais reais do seu projeto no Firebase.

4. **Inicie o Servidor Local:**
   * Caso utilize XAMPP, coloque o projeto dentro da pasta `htdocs` e acesse pelo navegador: `http://localhost/esg`.

## Estrutura do Projeto
- `application/`: Diretório contendo a lógica da aplicação (Controllers, Models, Views).
- `application/sql/`: Scripts SQL, como as tabelas do Ion Auth e migrations.
- `assets/`: Arquivos estáticos (CSS, JS, imagens, módulos como Firebase).
- `system/`: Core do framework CodeIgniter.
- `firebase-config.js`: Configurações de inicialização do Firebase para o lado cliente.

## Licença
Este projeto utiliza componentes e frameworks open-source (como CodeIgniter). Certifique-se de respeitar as licenças de cada biblioteca (ver comentários no topo dos arquivos principais).
