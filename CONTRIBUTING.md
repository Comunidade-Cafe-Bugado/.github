# Como contribuir

Este guia vale para todos os projetos da Comunidade Café Bugado. Se o repositório tiver um guia próprio, siga o dele.

## Quem pode contribuir

Issues e pull requests são abertos por quem faz parte da organização no GitHub. Se você ainda não faz parte, conheça a comunidade em [cafebugado.com.br](https://cafebugado.com.br) ou escreva para comunidade.cafebugado@gmail.com.

## Antes de começar

1. Procure uma issue aberta sobre o assunto. Se não houver, abra uma.
2. Comente na issue que você vai trabalhar nela, para ninguém fazer o mesmo trabalho.
3. Leia o README do projeto para instalar e rodar na sua máquina.

## Nossas branches

| Branch | Para que serve | Como recebe mudanças |
|---|---|---|
| `main` | Produção | Só por pull request da `develop`, com 2 aprovações |
| `develop` | Desenvolvimento | Por pull request, com 1 aprovação |

Se o repositório ainda não tiver a `develop`, use a `main` no lugar dela.

## Passo a passo

1. Crie uma branch a partir da `develop`, nunca da `main`:
   ```
   git switch develop
   git pull
   git switch -c feat/nome-curto
   ```
2. Faça commits pequenos, com mensagens que expliquem a mudança. Exemplos: `feat: adiciona filtro por data`, `fix: corrige link do rodapé`.
3. Teste no seu computador.
4. Envie a branch e abra um pull request para a `develop`.
5. Responda aos comentários da revisão e resolva as conversas.

## Cuidados

- Use o mesmo gerenciador de pacotes do projeto. Não adicione outro arquivo de lock.
- Nunca envie senhas, tokens ou arquivos `.env`.
- Prefira pull requests pequenos, com um assunto só.

## Encontrou uma falha de segurança?

Não abra uma issue pública. Se o repositório tiver a opção **Report a vulnerability** na aba **Security**, use esse canal. Se não tiver, escreva para comunidade.cafebugado@gmail.com.
