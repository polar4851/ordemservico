# Magestá Digital

Sistema web para gerenciamento de ordens de serviço, clientes, produtos e serviços.

## Requisitos

- Windows 10/11
- PHP **8.5 ou superior**, com as extensões exigidas pelo sistema
- MySQL 5.7+ ou MariaDB
- Composer 2+
- Apache (XAMPP ou ambiente equivalente)

> O projeto não funciona com versões antigas do PHP. Confira com `php -v` se está usando PHP 8.5 ou superior.

## Instalação no Windows

### 1. Prepare o ambiente

Instale:
- [XAMPP](https://www.apachefriends.org/) com Apache, MySQL e PHP 8.5+.
- [Composer](https://getcomposer.org/download/).

Inicie o Apache e o MySQL pelo painel do XAMPP. No terminal, confira a versão do PHP:

```powershell
php -v
```

Se aparecer uma versão inferior a 8.5, configure/instale um PHP compatível antes de continuar.

### 2. Baixe o projeto

Baixe o ZIP deste repositório, extraia e coloque a pasta em:

```
C:\xampp\htdocs\ordemservico
```

Abra o PowerShell dentro dessa pasta e instale as dependências:

```powershell
composer install --no-dev
```

Aguarde terminar. Esse comando cria a pasta `application/vendor`, necessária para o sistema iniciar.

### 3. Crie o banco de dados

Acesse [http://localhost/phpmyadmin](http://localhost/phpmyadmin), crie um banco de dados vazio (por exemplo, `magesta`) e mantenha o nome anotado.

### 4. Execute o instalador

Abra no navegador:

[http://localhost/ordemservico/install](http://localhost/ordemservico/install)

Preencha os dados do MySQL. Em uma instalação padrão do XAMPP, normalmente:
- Host: `localhost`
- Usuário: `root`
- Senha: deixe em branco, se você não definiu uma
- Banco: o nome criado no passo anterior

Cadastre também o usuário e a senha de administrador e conclua a instalação.

### 5. Acesse o sistema

Depois de instalado, entre em:

[http://localhost/ordemservico](http://localhost/ordemservico)

Apague a pasta `install` após concluir a instalação. Guarde com segurança o banco de dados e a pasta de armazenamento dos arquivos enviados.

## Observações

- Se o comando `composer` não for reconhecido, feche e abra novamente o PowerShell ou reinstale o Composer marcando a opção de adicioná-lo ao PATH.
- Se o instalador indicar extensões PHP ausentes, habilite-as no `php.ini` usado pelo Apache e reinicie o Apache.
- Para acessar o sistema por outros computadores ou publicar na internet, é necessário configurar um servidor adequadamente. Não exponha a instalação local diretamente à internet.

## Créditos e licença

Magestá Digital é uma versão modificada de um projeto open source. Os créditos e avisos de licença dos componentes e do projeto de origem devem ser preservados.
