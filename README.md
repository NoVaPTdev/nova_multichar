# nova_multichar

Seleção e criação de personagens do NOVA Framework. Ecrã de escolha de personagem e criador (aparência) antes de entrar no jogo.

## Dependências

- **nova_core** (obrigatório)
- **oxmysql**

## Instalação

1. Coloca a pasta `nova_multichar` em `resources/[nova]/`.
2. No `server.cfg` (deve carregar antes da maioria dos resources de gameplay):

```cfg
ensure nova_core
ensure oxmysql
ensure nova_multichar
```

3. O número máximo de personagens por conta é definido no `nova_core`.

## Configuração

Em `locales.lua` ajustas os textos da UI. A lógica de personagens (criação, spawn) está no core.

## Estrutura

- `client/main.lua` — UI de seleção e criador
- `server/main.lua` — carregar/guardar personagens
- `locales.lua` — textos
- `html/` — interface

## Documentação

[NOVA Framework Docs](https://github.com/NoVaPTdev).

## Licença

Parte do ecossistema NOVA Framework.
