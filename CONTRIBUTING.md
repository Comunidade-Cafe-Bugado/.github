# Como contribuir

Este guia vale para todos os projetos da Comunidade Café Bugado. Se o repositório tiver um guia próprio, siga o dele.

## Como entrar em um projeto

Para contribuir, você precisa fazer parte do time do projeto. Quem libera a entrada são os líderes.

1. Entre no [Discord](https://discord.gg/vm4DgYpz2m) ou no [WhatsApp](https://chat.whatsapp.com/C5hik5kZQuc5JoJlK2l733) da comunidade.
2. Chame um dos líderes do projeto e diga em qual projeto quer ajudar e qual é o seu usuário do GitHub.
3. Ative a [verificação em duas etapas](https://github.com/settings/security) na sua conta do GitHub. Ela é obrigatória na organização.
4. Aceite o convite da organização, pelo e-mail ou [por este link](https://github.com/orgs/Comunidade-Cafe-Bugado/invitation). Ele vale 7 dias.
5. Avise o líder, que coloca você no time. Até lá, você só consegue ler o código.

### Líderes

| Projeto | Líder |
|---|---|
| [codeCafe](https://github.com/Comunidade-Cafe-Bugado/codeCafe) | Dario Reis ([@darioreisjr](https://github.com/darioreisjr)) |
| [talentosComunidade](https://github.com/Comunidade-Cafe-Bugado/talentosComunidade) | Dario Reis ([@darioreisjr](https://github.com/darioreisjr)) |
| [siteOficial](https://github.com/Comunidade-Cafe-Bugado/siteOficial) | Dario Reis ([@darioreisjr](https://github.com/darioreisjr)) |
| [eventos](https://github.com/Comunidade-Cafe-Bugado/eventos) | Dario Reis ([@darioreisjr](https://github.com/darioreisjr)) |
| [eventosBackend](https://github.com/Comunidade-Cafe-Bugado/eventosBackend) | Julia Krisnarane ([@krisnarane](https://github.com/krisnarane)) |
| [eventosPainelAdminAngular](https://github.com/Comunidade-Cafe-Bugado/eventosPainelAdminAngular) | Dario Reis ([@darioreisjr](https://github.com/darioreisjr)) |
| [backendeventos-public-api](https://github.com/Comunidade-Cafe-Bugado/backendeventos-public-api) | Dario Reis ([@darioreisjr](https://github.com/darioreisjr)) |
| [bussola-bugada](https://github.com/Comunidade-Cafe-Bugado/bussola-bugada) | Dario Reis ([@darioreisjr](https://github.com/darioreisjr)) |
| [plataforma_cursos](https://github.com/Comunidade-Cafe-Bugado/plataforma_cursos) | Dario Reis ([@darioreisjr](https://github.com/darioreisjr)) |

Se o projeto ainda não estiver na lista, pergunte no Discord ou no WhatsApp quem está cuidando dele.

### Times

Cada repositório tem o próprio time. Você pode abrir issues, criar branches e enviar pull requests nos projetos dos times em que estiver. Para ajudar em outro projeto, fale com um dos líderes dele.

### Para quem lidera um projeto

| O que fazer | Quem faz |
|---|---|
| Convidar alguém para a organização | Um Owner. Passe a ele o usuário da pessoa |
| Colocar no time ou remover quem já é membro | O líder, na página do time, em **Members** |
| Revisar, fazer merge e organizar issues | O líder e o time |
| Mudar regras de branches, segredos ou acesso ao repositório | Um Owner |

- O líder tem o papel **Maintainer** no time e **Maintain** no repositório. O papel **Admin** fica só com os Owners, porque permite pular as aprovações.
- Todo acesso de escrita vem do time. Não dê acesso individual pelo repositório: ele continua valendo depois que a pessoa sai do time.
- Quem não é membro da organização não recebe acesso de escrita.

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
2. Faça commits pequenos, no [padrão de mensagens](#mensagens-e-títulos).
3. Teste no seu computador.
4. Envie a branch e abra um pull request para a `develop`, com o título no mesmo padrão.
5. Responda aos comentários da revisão e resolva as conversas.

## Mensagens e títulos

Commits e títulos de pull request seguem o [Conventional Commits](https://www.conventionalcommits.org/pt-br/): `tipo: descrição`, com o tipo em minúsculas.

| Tipo | Quando usar | Exemplo |
|---|---|---|
| `feat` | Funcionalidade nova | `feat: adiciona filtro por data` |
| `fix` | Correção | `fix: corrige link do rodapé` |
| `docs` | Documentação | `docs: explica a instalação` |
| `refactor` | Reorganização sem mudar o comportamento | `refactor: separa os serviços` |
| `perf` | Desempenho | `perf: reduz as consultas` |
| `test` | Testes | `test: cobre a tela de login` |
| `ci` | Verificações automáticas | `ci: confere o título do PR` |
| `chore` | Manutenção e pacotes | `chore: atualiza o React` |

Mudança que quebra quem já usa o projeto leva `!`: `feat!: remove a rota antiga`. Em parte dos projetos, uma verificação recusa títulos ou commits fora do padrão.

## Versões

Alguns projetos criam versões sozinhos depois da publicação na `main`, com base no tipo dos commits. Em geral, `fix` gera uma correção (1.0.1), `feat` gera uma novidade (1.1.0) e `!` gera uma versão incompatível (2.0.0); `docs`, `chore`, `test` e `ci` não geram versão. Nesses projetos, não crie tags à mão. As regras exatas ficam no guia de cada um.

## Cuidados

- Use o mesmo gerenciador de pacotes do projeto. Não adicione outro arquivo de lock.
- Nunca envie senhas, tokens ou arquivos `.env`.
- Prefira pull requests pequenos, com um assunto só.

## Encontrou uma falha de segurança?

Não abra uma issue pública. Se o repositório tiver a opção **Report a vulnerability** na aba **Security**, use esse canal. Se não tiver, escreva para comunidade.cafebugado@gmail.com.
