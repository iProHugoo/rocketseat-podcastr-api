# Podcastr API

> Arquivo JSON com os episódios que o site Podcastr mostra.

| | |
|---|---|
| **Origem** | Curso: Next Level Week 5, da Rocketseat (trilha de ReactJS) |
| **Situação** | Concluído (2021) |
| **Tecnologias** | JSON · JSON Server |
| **Site** | [rocketseat-podcastr](https://github.com/iProHugoo/rocketseat-podcastr) |

## Sobre o projeto

O [Podcastr](https://github.com/iProHugoo/rocketseat-podcastr) precisa de uma API para buscar os episódios. Como o foco do curso era a tela, os dados ficaram num arquivo só, o `db.json`, e o **JSON Server** transforma esse arquivo numa API, sem escrever código de servidor.

Ele fica num repositório separado para o site poder usá-lo de fora, como faria com uma API de verdade.

## O que tem no arquivo

São 10 episódios. Cada um tem:

| Campo | O que é |
|---|---|
| `id` | Identificador, usado também no endereço da página |
| `title` | Título |
| `members` | Participantes |
| `published_at` | Data de publicação |
| `thumbnail` | Endereço da capa |
| `description` | Descrição, em HTML |
| `file` | Áudio: endereço (`url`), tipo e duração em segundos |

## Como rodar

**Precisa de:** Node.js.

```bash
npx json-server@0.16 db.json -p 3333
```

| Endereço | O que devolve |
|---|---|
| `http://localhost:3333/episodes` | Todos os episódios |
| `http://localhost:3333/episodes/<id>` | Um episódio |
| `http://localhost:3333/episodes?_limit=2&_sort=published_at&_order=desc` | Os dois mais recentes |

A última linha é o tipo de busca que o site faz: o JSON Server já entende limite e ordem pelo endereço.

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
