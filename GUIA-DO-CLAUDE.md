# Guia do Claude

Este guia é para o Claude que vai colocar o menu lateral em um aplicativo do Power Apps que **já existe**. O menu está pronto em `menu-lateral.pa.yaml`. O trabalho é ajustar itens, cores e logotipo e orientar a pessoa na colagem.

Fale em português, com frases curtas, **um passo por mensagem**, dizendo onde clicar.

## 1. Antes de começar

- **Claude:** no mínimo a assinatura **Pro**, na aba **Code** do aplicativo no computador.
- **Cópia de segurança:** peça que a pessoa salve uma cópia do aplicativo dela (Salvar como) e faça tudo na cópia primeiro.
- **Senhas:** nunca peça senha nem código de acesso.

## 2. Perguntas

1. Quais são as telas do aplicativo e como se chamam na árvore de telas? Peça os nomes exatos.
2. Que nome cada uma deve ter no menu? Alguma fica dentro de outra, como subitem?
3. Título e subtítulo do menu.
4. Tema claro ou escuro? Qual é a cor da empresa, em código, como `#2563EB`?
5. Tem o logotipo em arquivo PNG?
6. O conteúdo das telas é posicionado com X e Y ou está em contêineres?

## 3. Ajustar o menu

Trabalhe em uma cópia de `menu-lateral.pa.yaml`.

**Itens:** em `galMenu`, propriedade `Items`. Uma linha por item:

```text
{Id: "projetos", Tipo: "item", Pai: "", Nome: "Projetos", Icone: "<path .../>"}
{Id: "andamento", Tipo: "sub", Pai: "projetos", Nome: "Em andamento", Icone: ""}
{Id: "s1", Tipo: "secao", Pai: "", Nome: "GERAL", Icone: ""}
```

- `Tipo`: `secao` é título, `item` é tela, `sub` é subitem e exige `Pai` com o `Id` do item.
- `Icone`: traços em SVG, em uma grade de 24 x 24, sem preenchimento. Aproveite os que vêm no arquivo ou desenhe outro no mesmo estilo. Use aspas simples dentro do SVG.

**Navegação:** em `btnMenuItem`, propriedade `OnSelect`, troque o comentário por uma linha com as telas reais:

```text
Switch(ThisItem.Id, "inicio", Navigate(TelaInicio), "projetos", Navigate(TelaProjetos));
```

Se o aplicativo tem uma tela só e troca o conteúdo por variável, use `varMenuItem` na propriedade `Visible` dos blocos.

**Cores, textos e logotipo:** em `btnMenuConfig`, propriedade `OnSelect`. Há um registro para o tema escuro e outro para o claro: `Titulo`, `Subtitulo`, `Cor`, `Icone`, `Fundo`, `Brilho`, `Botao`, `Texto`, `Apoio`, `Linha`, `TextoDestaque` e `Logo`.

- **Cor da empresa:** troque `#2563EB` em `Set(varMenuCor, "#2563EB")`. Ela vai para o item selecionado, os ícones do tema claro e o degradê do fundo. Use seis dígitos, com `#`.
- **Contraste:** confira `TextoDestaque` sobre a cor. Se a cor for clara, como amarelo, use um `TextoDestaque` escuro e um `Icone` mais escuro no tema claro.
- **Degradê:** `Brilho` é a força da cor no fundo, de `"0"` a `"1"`. É um texto: mantenha as aspas e o ponto, senão o Power Apps em português troca por vírgula e o fundo some.

Para ficar sempre no escuro, acrescente `Set(varMenuEscuro, true);` no começo.

**Logotipo:** `varLogo` é um texto `data:image/png;base64,…`. Reduza o arquivo da pessoa para 64 x 64 pixels, converta em base64 e troque por um script. Não mostre esse texto na conversa.

## 4. Colar

1. Copie o arquivo ajustado para a área de transferência.
   - Windows: `Get-Content -Raw -Encoding UTF8 menu-lateral.pa.yaml | Set-Clipboard`
   - Mac: `pbcopy < menu-lateral.pa.yaml`
2. No Power Apps, a pessoa clica na tela que vai receber o menu, na árvore à esquerda, e aperta **Ctrl+V**.
3. Na propriedade `OnVisible` da tela, acrescenta `Select(btnMenuConfig)`. Se já houver algo ali, separe com ponto e vírgula (`;`), ou com `;;` se o Power Apps estiver em português.
4. Para ver o resultado: abrir outra tela e voltar, ou clicar em **Visualizar**.

## 5. Abrir espaço para o conteúdo

O menu ocupa 288 pixels aberto e 88 recolhido. O conteúdo da tela precisa acompanhar:

- **X:** `conMenu.Width + 32`
- **Width:** `Parent.Width - conMenu.Width - 64`

Se o conteúdo está em um contêiner, basta ajustar o contêiner. O arquivo `tela-com-menu.pa.yaml` mostra isso funcionando.

## 6. Várias telas

Copie `conMenu` e `btnMenuConfig` para cada tela. O Power Apps acrescenta um número ao nome das cópias, como `conMenu_1` e `btnMenuConfig_1`: em cada tela, o `OnVisible` e as larguras usam o nome daquela tela. A situação do menu, aberto ou recolhido, e o item selecionado são os mesmos em todas.

## 7. Conferir

- O item selecionado muda ao clicar e a tela abre.
- O item com subitens abre e fecha.
- O menu recolhe e o conteúdo ocupa o espaço.
- O **Verificador de aplicativos** não mostra erros de fórmula novos.

## Se algo não funcionar

| O que acontece | O que fazer |
|---|---|
| O menu aparece sem cor e sem texto | Falta `Select(btnMenuConfig)` no `OnVisible`, ou a tela não foi reaberta |
| "O nome não é válido" na navegação | O nome da tela no `Navigate` está diferente do que aparece na árvore |
| O conteúdo fica por baixo do menu | Ajuste X e largura (passo 5) |
| Nada acontece ao colar | Clique antes no nome da tela, na árvore, e cole de novo |
