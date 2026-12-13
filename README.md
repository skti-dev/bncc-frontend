# BNCC App

App de questionários de Português, Matemática e Ciências alinhados à BNCC, com histórico de resultados, feito com React Native e Expo.

![Expo 54](https://img.shields.io/badge/Expo-54-000020?logo=expo&logoColor=white)
![React Native 0.81](https://img.shields.io/badge/React_Native-0.81-61dafb?logo=react&logoColor=black)
![TypeScript 5.9](https://img.shields.io/badge/TypeScript-5.9-3178c6?logo=typescript&logoColor=white)

<img src="docs/images/inicio.jpg" width="320" alt="Tela inicial do app com os botões de Português, Matemática e Ciências">

[Ver outros projetos no hub](https://skti-dev.github.io/portfolio-vue-3/)

## Sobre

Aplicativo para estudantes responderem questionários e acompanharem o desempenho. Faz parte de um conjunto com a API [bncc-backend](https://github.com/skti-dev/bncc-backend) e o [gerador de questões](https://github.com/skti-dev/question-generator). Para entrar é preciso ter um usuário cadastrado no banco da API; não há cadastro pelo app.

| Facilidade de uso | Status |
|---|---|
| Baixa e instala | Funcional |

## Funcionalidades

- Login com e-mail e senha, mantido no aparelho.
- Questionários por disciplina, filtrados pelo ano escolar do usuário e em ordem embaralhada.
- Questões com imagem de apoio, quando houver.
- Confirmação e resumo com o gabarito ao final.
- Histórico de resultados com rolagem contínua e atualização ao puxar.
- Detalhe de cada resultado, comparando a resposta dada com o gabarito.

## Imagens

| Login | Questão |
|---|---|
| <img src="docs/images/login.jpg" width="280" alt="Tela de login"> | <img src="docs/images/questao.jpg" width="280" alt="Questão de matemática com quatro alternativas"> |
| **Confirmação** | **Resumo** |
| <img src="docs/images/finalizar.jpg" width="280" alt="Confirmação antes de finalizar o questionário"> | <img src="docs/images/resumo.jpg" width="280" alt="Resumo com acertos e gabarito"> |
| **Meus resultados** | **Detalhes** |
| <img src="docs/images/resultados.jpg" width="280" alt="Lista de resultados anteriores"> | <img src="docs/images/detalhes.jpg" width="280" alt="Detalhes de um resultado, questão por questão"> |
| **Gabarito** | |
| <img src="docs/images/gabarito.jpg" width="280" alt="Questão completa com a resposta dada e o gabarito"> | |

## Como usar

### Rodar localmente

Requisitos: [Node.js](https://nodejs.org/) 20.19 ou mais novo, npm e o app Expo Go ou um emulador Android/iOS.

```bash
git clone https://github.com/skti-dev/bncc-frontend.git
cd bncc-frontend
npm install
npm start
```

Leia o QR code com o Expo Go ou tecle `a` (Android), `i` (iOS) ou `w` (web) no terminal.

| Comando | O que faz |
|---|---|
| `npm start` | Servidor do Expo |
| `npm run android` | Abre no Android |
| `npm run ios` | Abre no iOS (só em macOS) |
| `npm run web` | Abre no navegador |
| `npm run lint` | Lint do código |

## Configuração

Não é preciso configurar variáveis: o app usa o endereço da API definido em [`constants/api.ts`](constants/api.ts). Para usar a sua API, edite esse arquivo. O `.env.example` traz `API_URL`, mas o Expo só repassa ao app variáveis com o prefixo `EXPO_PUBLIC_`, então um `.env` com `API_URL` não tem efeito.

A API só aceita chamadas de navegador vindas das origens liberadas no CORS; para testar a versão web contra a sua API, inclua o endereço local nessa lista.

## Stack

- [Expo](https://expo.dev/) 54 e [React Native](https://reactnative.dev/) 0.81
- Expo Router
- TypeScript
- Axios e AsyncStorage

## Estrutura

```
app/          # telas (Expo Router): login, abas, questões e detalhes
components/   # componentes dos questionários e de interface
services/     # chamadas à API
contexts/     # autenticação
hooks/        # tema por disciplina
constants/    # endereço da API e cores
```

## Créditos e avisos

- Projeto escolar feito em grupo na organização [projcdv1-cmd](https://github.com/projcdv1-cmd). Este repositório é um fork de [projcdv1-cmd/bncc-frontend](https://github.com/projcdv1-cmd/bncc-frontend).
- Habilidades: [Base Nacional Comum Curricular](https://basenacionalcomum.mec.gov.br/) (MEC). Projeto independente, sem vínculo com o MEC.

## Licença

A licença deste projeto está sendo definida com os coautores. Por enquanto não há arquivo `LICENSE`.

---

Feito por [Augusto Seabra](https://github.com/skti-dev) · parte do [hub de projetos](https://skti-dev.github.io/portfolio-vue-3/)
