# Operação do Lessa Care

O app é usado todos os dias pela família e pelas cuidadoras. Este guia explica como mudar algo sem atrapalhar ninguém.

## 1. Como as peças se encaixam

| Peça | Onde fica | Observação |
|---|---|---|
| App (React + Vite, PWA) | GitHub Pages: https://thigaoribeiro.github.io/escala-irmaos/ | Publicado a partir da `main` |
| Banco, login e tempo real | Supabase | Alterado só por migrations em `supabase/migrations/` |
| Gestão de cuidadoras e senhas | Função `caregiver-admin` no Supabase | **Não** é publicada pelo GitHub Actions |

| Automação | Quando roda | O que faz |
|---|---|---|
| `ci.yml` | Em todo Pull Request | Lint, testes e build. Não publica nada |
| `deploy.yml` | Em todo push na `main` | **Publica o app**. Não roda os testes |
| `verificar-token.yml` | Segundas-feiras | Alarme do token do Supabase ([CREDENCIAIS.md](CREDENCIAIS.md)) |

## 2. Publicar uma mudança

Não existe ambiente de teste separado: o que entra na `main` vai para a família.

1. Crie uma branch: `git switch -c fix/descricao-curta`
2. Faça a mudança e rode `npm run lint`, `npm test` e `npm run build`.
3. Envie a branch e abra um Pull Request.
4. Espere o CI ficar **verde**.
5. Se houver mudança no banco, siga a seção 3 **antes** do merge.
6. Faça o merge de preferência fora dos horários de troca de plantão (07h e 19h).
7. Acompanhe o deploy na aba **Actions** e confira o site.

**Conferência depois de publicar:**
- [ ] O app abre sem pedir login de novo.
- [ ] Escalas mostra a semana atual.
- [ ] Diário abre e mostra os plantões recentes.
- [ ] Estoque abre.
- [ ] Configurações abre para os irmãos.

## 3. Mudanças no banco

- Toda mudança vira um arquivo em `supabase/migrations/`, revisado no Pull Request.
- Escreva também como desfazer. Exemplo: `docs/implementacao/sql/estoque_e1_rollback.sql`.
- Quem aplica em produção é o dono, no **SQL Editor** do Supabase.
- Ordem: **primeiro o banco, depois o app**. A versão publicada precisa continuar funcionando com o banco novo.
- Antes de alterar tabelas com dados, tenha uma cópia de segurança.

## 4. Desfazer uma publicação

1. No GitHub, abra o Pull Request que causou o problema e clique em **Revert**.
2. Faça o merge do novo Pull Request. A versão anterior é publicada de novo.

Isso desfaz **só o app**. O banco precisa do script de reversão próprio.

## 5. Quando algo dá errado

| Situação | O que fazer |
|---|---|
| O app não abre para ninguém | Veja se o último deploy em **Actions** falhou. Se começou após um merge, desfaça (seção 4). |
| O app mostra "Banco indisponível" | Confira o projeto no painel do Supabase. |
| Só uma pessoa tem problema | Peça para fechar e abrir o app; ele se atualiza sozinho. |
| Uma cuidadora não consegue entrar | Configurações → Cuidadoras → **Redefinir senha**. |
| O alarme do token avisou | [CREDENCIAIS.md](CREDENCIAIS.md), seção 3. O app continua funcionando. |

## 6. Agenda de manutenção

| Quando | O quê |
|---|---|
| 18/01/2027 | Primeiro aviso do alarme do token |
| Até 01/02/2027 | Renovar o token do Supabase |
| Até 28/06/2027 | Refazer o login do GitHub CLI, se ele pedir |

## 7. Registro de manutenção

| Data | O que mudou |
|---|---|
| 28/12/2026 | Alarme do token protegido contra a pausa de 60 dias. Guias de operação e de ambiente criados. Nenhuma mudança no app ou no banco. |

Acrescente uma linha a cada manutenção. O repositório é **público**: não registre senhas, tokens nem dados de saúde.
