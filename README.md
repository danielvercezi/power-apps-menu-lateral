# Menu lateral para Power Apps

Um menu lateral profissional para quem já tem aplicativos no Power Apps. Recolhe para dar espaço à tela, abre subitens, mostra quem está conectado, vem em tema claro e escuro e assume a cor da sua empresa. Não usa conector nem componente externo.

Parte do módulo Power Apps com IA da [Biblioteca Executiva](https://analyticscorp.com.br/), da Corp Analytics.

![Menu aberto, tema claro](imagens/claro.jpg)

![Menu aberto, tema escuro](imagens/escuro.jpg)

![Menu aberto, tema escuro com outra cor](imagens/cor.jpg)

## Antes de começar

- **Acesso ao Power Apps** e permissão para editar o aplicativo que vai receber o menu.
- **Claude: no mínimo a assinatura Pro**, com o [aplicativo no computador](https://claude.ai/download), na aba **Code**.

## Como implementar no seu aplicativo

1. Abra o aplicativo do Claude no computador e entre na aba **Code**.
2. Escolha uma pasta vazia, por exemplo "Menu lateral".
3. Cole esta frase:

```text
Quero colocar este menu lateral no meu aplicativo do Power Apps. Baixe os arquivos de https://github.com/danielvercezi/power-apps-menu-lateral, leia o GUIA-DO-CLAUDE.md e siga o passo a passo comigo: pergunte as minhas telas, a cor e o logotipo, ajuste o menu e me oriente em cada clique.
```

4. Responda às perguntas e cole o resultado na sua tela.

Para conhecer antes de alterar o seu aplicativo, crie um aplicativo em branco e cole nele o arquivo `tela-com-menu.pa.yaml`.

## O que vem no menu

| Recurso | Como funciona |
|---|---|
| **Recolher e abrir** | Um clique leva o menu de 288 para 88 pixels, e o conteúdo da tela acompanha |
| **Subitens** | "Projetos" abre "Em andamento" e "Concluídos" |
| **Seções** | Títulos que separam os grupos de telas |
| **Ícones** | Dez ícones em vetor, desenhados no próprio código |
| **Tema claro e escuro** | Uma variável muda o menu inteiro |
| **Cor da empresa** | Uma variável com a cor, e o menu ajusta o destaque, os ícones e o fundo |
| **Usuário** | Foto, nome e e-mail de quem está conectado |
| **Teclado** | Os itens recebem foco e têm dica de texto |

![Menu recolhido](imagens/recolhido.jpg)

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `GUIA-DO-CLAUDE.md` | O passo a passo que o Claude segue com você |
| `menu-lateral.pa.yaml` | Só o menu, para colar em uma tela que já existe |
| `tela-com-menu.pa.yaml` | Uma tela de exemplo com o menu, para testar |
