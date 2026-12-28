# Preparar um computador para trabalhar no projeto

Passo a passo para Windows. Nada aqui afeta o app que a família usa.

## 1. Instalar as ferramentas

No PowerShell:

```powershell
winget install --id Git.Git -e
winget install --id OpenJS.NodeJS.22 -e
winget install --id GitHub.cli -e
```

Feche e reabra o VS Code. Use o **Node 22**, a mesma versão da publicação.

O Docker só é necessário para os testes de banco (seção 4).

## 2. Entrar no GitHub

```powershell
gh auth login --hostname github.com --git-protocol https --web
```

Escolha **Set up gh as your Git credential helper**, copie o código de 8 caracteres e autorize no navegador.
Para conferir: `gh auth status`.

## 3. Baixar o projeto

```powershell
cd C:\Users\thiag\Documents\Projetos
git clone https://github.com/ThigaoRibeiro/escala-irmaos.git
cd escala-irmaos
npm ci
```

A pasta de trabalho atual é `C:\Users\thiag\Documents\Projetos\escala-irmaos`. Documentos antigos em
`docs/implementacao/` citam outros caminhos; eles são registro histórico.

## 4. Comandos do dia a dia

| Comando | Para que serve |
|---|---|
| `npm run dev` | Abre o app no computador |
| `npm run lint` | Procura erros comuns no código |
| `npm test` | Roda os testes (não precisa de banco) |
| `npm run test:tz` | Roda os testes em 3 fusos horários |
| `npm run build` | Gera a versão de publicação em `dist/` |

Os 46 testes de banco aparecem como **pulados** no `npm test`. Eles exigem o Docker e o Supabase local
(`scripts/estoque/db-local.ps1`) e a variável `ESTOQUE_DB_TEST=1`.

**Não coloque as chaves de produção no `.env` para desenvolver:** o app aberto no computador passaria a gravar nos
dados reais da família. Sem elas, o app não se conecta ao banco e para na tela de login.

## 5. Problemas conhecidos

| Sintoma | Solução |
|---|---|
| `gh: command not found` ou `node: command not found` | Reabra o VS Code. O terminal MSYS2/UCRT64 pode não herdar o PATH do Windows: use o PowerShell. |
| Todos os testes falham com `Cannot read properties of undefined (reading 'config')` | Use `npm test`. O erro aparece ao chamar o Vitest direto com a pasta aberta em `c:` minúsculo. |
| `fatal: not a git repository` numa pasta que tem `.git` | A cópia local está danificada. **Copie a pasta inteira como backup** e clone de novo (seção 3). O GitHub é a fonte da verdade. |

O último caso ocorreu em 28/12/2026: a cópia local estava incompleta e foi restaurada a partir do GitHub. O app
publicado não foi afetado. Para evitar perda, envie sua branch ao GitHub ao fim de cada dia de trabalho.
