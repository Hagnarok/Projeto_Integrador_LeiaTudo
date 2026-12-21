# LeiaTudo — Projeto Integrador

Projeto acadêmico de desenvolvimento web, com foco em organização, navegação e pesquisa de conteúdo. O histórico do projeto registra a implementação de barra de pesquisa, modo noturno e melhorias na navegação por gêneros.

## Tecnologias

- PHP 8.2 e Apache
- MySQL
- Composer e PHPMailer
- Docker e Docker Compose

## Estrutura

| Pasta ou arquivo | Finalidade |
| --- | --- |
| [public/](public/) | Arquivos públicos da aplicação |
| [src/](src/) | Código PHP da aplicação |
| [assets/data/](assets/data/) | Dados de inicialização do ambiente |
| [composer.json](composer.json) | Dependências PHP e autoload |
| [Dockerfile](Dockerfile) | Imagem PHP/Apache |
| [docker-compose.yml](docker-compose.yml) | Ambiente web e banco de dados |

## Desenvolvimento local

Com Docker e Docker Compose instalados, revise o arquivo de configuração e substitua as senhas de exemplo por valores locais apropriados. Em seguida, execute na raiz:

```bash
docker compose up --build
```

O serviço web está configurado para a porta 80. Acesse `http://localhost` após a inicialização. Para interromper os serviços, use `docker compose down`.

## Status

Projeto integrador acadêmico. O ambiente descrito é o do arquivo Docker Compose; a execução depende da configuração local.
