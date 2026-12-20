# WordPress com Docker Compose

Projeto da **Ficha Laboratorial nº 6 – Distribuição e operação de software** (Engenharia de Software, ISCTE, 2026/2027).

Aplicação multi-contentor que corre um site **WordPress** (com o meu CV) ligado a uma base de dados **MySQL**, administrável através do **phpMyAdmin**. Tudo é configurado com **Docker Compose**.

## Acesso (wp-admin)

| Item | Valor |
|------|-------|
| Porta do site | `80` |
| Site | http://localhost |
| Administração | http://localhost/wp-admin |
| Utilizador wp-admin | joana |
| Password wp-admin | FICH@deE$ |
| phpMyAdmin | http://localhost:8081 (porta `8081`) |
| Login phpMyAdmin | utilizador `root`, password = `MYSQL_ROOT_PASSWORD` do `.env` |

## Estrutura do repositório

```
WordPress/
|-- docker-compose.yml   <- 3 serviços + rede + volume
|-- db/
|   `-- backup.sql       <- mysqldump da base de dados
|-- wp-content/          <- temas, plugins e uploads
|-- docs/
|   `-- designer.png     <- esquema da base de dados (phpMyAdmin)
|-- .gitignore           <- ignora o .env
`-- README.md
```

## Como executar

**Pré-requisito:** Docker Desktop instalado e em execução.

1. Clonar o repositório:
   ```
   git clone https://github.com/LEI-123281/WordPress.git
   cd WordPress
   ```
2. Criar um ficheiro `.env` na raiz (não está no repositório, porque contém passwords):
   ```
   MYSQL_ROOT_PASSWORD=rootpass123
   MYSQL_USER=wpuser
   MYSQL_PASSWORD=wppass123
   ```
3. Arrancar os contentores:
   ```
   docker compose up -d
   ```
4. Esperar que o serviço `db` fique *healthy* (`docker compose ps`) e abrir http://localhost.

Na **primeira execução**, o MySQL importa automaticamente o `db/backup.sql`, por isso o site aparece já com o CV, sem ser preciso instalar o WordPress de novo.

Para parar:
```
docker compose down        # pára e remove os contentores (mantém os dados)
docker compose down -v     # remove também o volume da base de dados
```

> Se alterares o `backup.sql` ou quiseres repetir a importação, é preciso usar `docker compose down -v`, porque o MySQL só importa os ficheiros de `/docker-entrypoint-initdb.d` quando o volume está vazio.

## Como funciona o `docker-compose.yml`

O ficheiro define **3 serviços**, uma **rede** e um **volume**.

### Serviço `db` (MySQL)
- Imagem `mysql:latest`.
- Cria a base de dados `wordpress` e o utilizador definido no `.env`.
- Volume `db_data`: guarda os dados do MySQL de forma persistente, para não se perderem quando o contentor é recriado.
- `./db:/docker-entrypoint-initdb.d`: tudo o que estiver nesta pasta (o `backup.sql`) é executado na primeira inicialização.
- `healthcheck`: testa com `mysqladmin ping` se o MySQL está pronto. Os outros serviços só arrancam depois de ele estar *healthy*.
- Não publica nenhuma porta no host: só é acessível pelos outros contentores, através da rede interna.

### Serviço `phpmyadmin`
- Imagem `phpmyadmin:latest`, ligada ao serviço `db` (`PMA_HOST: db`).
- Publicado em `8081:80`.
- `depends_on` com `service_healthy`: espera que a base de dados esteja pronta.

### Serviço `wordpress`
- Imagem `wordpress:latest`, liga-se à base de dados através das variáveis `WORDPRESS_DB_*`.
- `./wp-content:/var/www/html/wp-content`: a pasta de temas, plugins e uploads fica no meu computador (e portanto no repositório).
- Publicado em `80:80`.

### Rede e volume
- Rede `back`: rede interna onde os 3 contentores comunicam usando o nome do serviço (`db`, `wordpress`, `phpmyadmin`) como hostname.
- Volume `db_data`: persistência dos dados do MySQL.

### Variáveis de ambiente
As passwords não estão escritas no `docker-compose.yml`: são lidas do ficheiro `.env` com a sintaxe `${VARIAVEL}`. O `.env` está no `.gitignore` para não ser enviado para o GitHub.

## Base de dados

O WordPress criou **12 tabelas** na base de dados `wordpress`. O esquema abaixo foi obtido no phpMyAdmin, na funcionalidade **Designer**.




![Esquema da base de dados do WordPress (Designer do phpMyAdmin)](docs/designer.png)

| Tabela | Conteúdo |
|--------|----------|
| `wp_posts` | Artigos e páginas (incluindo a página do CV) |
| `wp_postmeta` | Metadados dos posts |
| `wp_users` / `wp_usermeta` | Utilizadores e respetivos metadados |
| `wp_options` | Configurações do site |
| `wp_comments` / `wp_commentmeta` | Comentários e metadados |
| `wp_terms`, `wp_term_taxonomy`, `wp_term_relationships`, `wp_termmeta` | Categorias, etiquetas e a sua ligação aos posts |
| `wp_links` | Links (funcionalidade legada) |

## Como foram gerados os ficheiros de backup

**Dump da base de dados** (`db/backup.sql`):
```
docker compose exec db sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --set-gtid-purged=OFF wordpress > /tmp/backup.sql'
docker compose cp db:/tmp/backup.sql ./db/backup.sql
```
O dump é criado dentro do contentor e só depois copiado, porque o operador `>` do PowerShell grava em UTF-16 e estraga o ficheiro.

**`wp-content/`:** como o compose já monta esta pasta no host (bind mount), ela já existe localmente com os temas, plugins e uploads. Não é necessário copiá-la do contentor.

## Tecnologias

- Docker e Docker Compose
- WordPress
- MySQL
- phpMyAdmin
- Git e GitHub