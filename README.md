# Bibliotech — Front-end

[![Deploy](https://img.shields.io/badge/deploy-github%20pages-181717?logo=github)](https://stevesilvas.github.io/Bibliotech_React/)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-4.9-3178C6?logo=typescript&logoColor=white)
![CRA](https://img.shields.io/badge/Create%20React%20App-09D3AC?logo=createreactapp&logoColor=white)

Interface web do sistema de gestão de biblioteca Bibliotech. É a metade front-end do par com a [Bibliotech_Node API](https://github.com/SteveSilvas/Bibliotech_Node): cadastro e login de usuários, catálogo de livros, categorias e área restrita para quem está autenticado.

**No ar:** [stevesilvas.github.io/Bibliotech_React](https://stevesilvas.github.io/Bibliotech_React/)

## Telas

| Rota | Acesso | O que faz |
|---|---|---|
| `/` | público | Home de apresentação do sistema |
| `/login` | público | Login por e-mail/senha ou pelo Google |
| `/register` | público | Cadastro de usuário, com busca de endereço por CEP |
| `/app` | privado | Área do usuário logado |
| `/app/books` | privado | Catálogo: listar, cadastrar e organizar por categoria |
| `/app/profile` | privado | Perfil do usuário |
| `/app/logout` | privado | Encerra a sessão |

A separação entre páginas públicas e privadas está nos navegadores: `NavigatorPublic` e `NavigatorPrivate` renderizam menus diferentes conforme o estado de autenticação mantido em `App.tsx`.

## Autenticação

Dois caminhos convivem na tela de login:

- **E-mail e senha** — `POST /users/login` na API Node, com o resultado guardado no estado do `App`.
- **Google** — `@react-oauth/google` com `GoogleOAuthProvider`, lendo o `clientId` de `REACT_APP_CLIENT_ID`.

O estado de autenticação (`authenticated`, `userLogged`) vive no componente raiz e desce por props para as rotas — sem Context ou store externo, coerente com o tamanho do projeto.

## Integração com a API

O cliente HTTP é um `axios.create` em `src/services/Api.ts`, apontando para `http://localhost:4200` (porta padrão da API Node). Ajuste ali para o seu ambiente.

O `package.json` também traz um `proxy` para a API publicada no Railway (`hello-bib.up.railway.app`), usado quando o front roda em desenvolvimento e precisa falar com o back remoto.

O cadastro usa o **ViaCEP** direto do navegador (`src/components/GetCep`) para preencher o endereço a partir do CEP — o campo é sanitizado para dígitos e truncado em 8 caracteres antes da requisição.

## Componentes reutilizáveis

O projeto não usa biblioteca de UI: os componentes base foram escritos à mão e reaproveitados nas telas.

| Componente | Papel |
|---|---|
| `GenericInput` | Campo de formulário com label e validação visual |
| `GenericButton` | Botão com variantes de estilo |
| `GenericList` | Lista genérica, usada no catálogo |
| `Panel` / `BlockBox` | Blocos de layout das páginas internas |
| `NotificationsModal` + `SuccessModal` / `ErrorModal` | Feedback de sucesso e erro, acionado por qualquer página |
| `Confirm` | Diálogo de confirmação |
| `NavigatorBar` + `NavigatorPublic` / `NavigatorPrivate` | Navegação por estado de autenticação |
| `GetCep` | Busca de endereço no ViaCEP |

```mermaid
flowchart TD
    App --> GoogleOAuthProvider
    App --> NavigatorBar
    App --> AppRoutes
    App --> NotificationsModal
    AppRoutes --> Public["Públicas: Home, Login, Register"]
    AppRoutes --> Private["Privadas: MainPage, Books, Profile, Logout"]
    Private --> Books
    Books --> BooksList
    Books --> AddBook
    Books --> Categories
    BooksList --> GenericList
    BooksList --> Panel
    AddBook --> GenericInput
    AddBook --> GenericButton
    Register --> GetCep
    Books -.->|axios| API[(Bibliotech_Node API)]
    Login -.->|axios| API
```

## Como rodar

```bash
git clone https://github.com/SteveSilvas/Bibliotech_React.git
cd Bibliotech_React
npm install

# login com Google precisa do client id
echo "REACT_APP_CLIENT_ID=seu-client-id.apps.googleusercontent.com" > .env.local

npm start
```

Abre em `http://localhost:3006` — o script `start` fixa essa porta (`set PORT=3006`) para não conflitar com a API. Em Linux/macOS, ajuste para `PORT=3006 react-scripts start`.

A API precisa estar rodando em `http://localhost:4200`. Sem ela, as telas públicas abrem, mas login, cadastro e catálogo falham.

```bash
npm run build     # build de produção
npm run deploy    # publica no GitHub Pages
```

## Estado atual e limitações

- **Create React App com react-scripts 2.x**, bem abaixo da versão atual. Migrar para Vite é a evolução óbvia e elimina boa parte das dependências de build.
- **`MainPage` e `Profile` são placeholders** ("Home Page Usuário Logado", "Perfil"). A área logada de fato é a de livros.
- **Sessão só em memória.** Recarregar a página derruba o estado de autenticação, porque não há persistência em `localStorage` nem refresh token.
- **`onDelete` do catálogo é um `alert("Delete")`**, ainda sem chamada à API.
- **Dependências sem uso**: `react-beautiful-dnd` e `cors` estão no `package.json` mas não são importados no código.
- **`Validators.IsValidEmail` devolve o próprio e-mail** em vez de validar — função incompleta, hoje sem uso.
- **Deploy no GitHub Pages** com `homepage` fixo no `package.json`; trocar de domínio exige ajustar esse campo.
- **Sem testes de verdade**: só o `App.test.tsx` gerado pelo CRA.

## Estrutura

```
Bibliotech_React/
├── public/                      # index.html, manifest, favicon
└── src/
    ├── @Types/                  # Book, Category, User, Facets, MessageModal...
    ├── Pages/
    │   ├── HomePage/
    │   ├── PagesPublics/        # Login, Register
    │   └── PagesPrivates/       # MainPage, Books (List/Add/Categories), Profile, Logout
    ├── components/
    │   ├── Buttons/GenericButton
    │   ├── Input/GenericInput
    │   ├── GenericList/
    │   ├── Panel/ BlockBox/
    │   ├── Notifications/       # NotificationsModal, SuccessModal, ErrorModal
    │   ├── Confirm/
    │   ├── GetCep/
    │   └── Navigator/           # NavigatorBar, NavigatorPublic, NavigatorPrivate
    ├── functions/               # Converters, validators
    ├── routes/AppRoutes.tsx
    ├── services/Api.ts          # axios apontando para a API Node
    ├── App.tsx                  # estado de autenticação e modais
    └── index.tsx
```
