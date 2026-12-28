# Catálogo e Reposição (ciclos 15, 18 e 19/2026 · 01/2027)

App web para consultar o catálogo da revista e montar a lista de reposição da loja. Funciona no celular (Android e iPhone) e no computador. Não precisa de servidor: roda no GitHub Pages.

- **Consulta:** 1.291 códigos de todas as revistas carregadas (os ciclos anteriores não se perdem), com miniatura, pontos, variante, tamanho, linha, descrição, ciclos em que o produto aparece e páginas de cada revista. Não mostra preços. Busca por nome ou código e funciona sem acento.
- **Filtros:** ciclo, categoria, linha, tipo, destaque e "na reposição". Dá para ordenar por ordem da revista (a mais recente primeiro), nome ou código.
- **Lojas:** cada loja (Shopping, 16 de Maio, Aroma Rosa) tem sua própria lista de reposição. O aparelho lembra a loja e o solicitante; para trocar, toque no botão **Loja** no topo.
- **Reposição:** toque em **+ Repor** e digite a quantidade. Se o produto já estiver no carrinho, o app avisa e pergunta se deseja incluir de novo (a quantidade é somada). A lista fica na ordem em que os produtos foram adicionados e é compartilhada entre todos os aparelhos da loja, com o nome de quem alterou por último.
- **Relatório:** gera um PDF com loja, solicitante, data e as colunas Foto, Código, Qtd e Produto. Envia direto pelo WhatsApp (no celular) ou baixa o arquivo.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O app |
| `config.js` | Configuração do Firebase (você preenche) |
| `catalogo.json` | Dados dos produtos |
| `fotos.json` | Miniaturas dos produtos |
| `database.rules.json` | Regras de segurança do Firebase |
| `firebase-*.js`, `jspdf*.js` | Bibliotecas (Firebase e gerador de PDF), já incluídas |

## 1. Publicar no GitHub Pages

1. No GitHub, crie um repositório **público** (ex.: `catalogo-reposicao`).
2. Clique em **Add file → Upload files** e arraste **todos os arquivos** desta pasta (todos ficam na raiz, sem subpastas). Clique em **Commit changes**.
3. Vá em **Settings → Pages**. Em *Source* escolha **Deploy from a branch**, depois a branch **main** e a pasta **/ (root)**. Clique em **Save**.
4. Em 1 ou 2 minutos o link fica disponível: `https://SEU-USUARIO.github.io/catalogo-reposicao/`

Sem o passo 2 abaixo o app já funciona, mas em **modo local**: a lista fica só no aparelho de quem usa. Um aviso amarelo no topo mostra isso.

## 2. Ativar a lista compartilhada (Firebase)

Recomendo um **projeto novo** no Firebase só para este app. As regras do passo 5 **substituem** todas as regras do banco. Se for usar um projeto que já existe, não substitua: copie só o bloco `"reposicao"` para dentro das regras atuais.

1. Abra o [console do Firebase](https://console.firebase.google.com) e crie um projeto (o Analytics pode ficar desligado).
2. Vá em **Build → Realtime Database → Create database**, escolha qualquer local e comece em **modo bloqueado**.
3. Vá em **Build → Authentication → Get started → Sign-in method → Anonymous** e clique em **Enable**.
4. Copie a configuração do app:
   1. Vá em **Project settings** (engrenagem) → **Your apps** → ícone **</>**.
   2. Registre o app (sem Hosting) e copie o objeto `firebaseConfig`.
   3. Abra o `config.js`, troque `null` pelo objeto copiado e salve no GitHub. Confira se ele tem a linha `databaseURL`.

   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "...",
     authDomain: "seu-projeto.firebaseapp.com",
     databaseURL: "https://seu-projeto-default-rtdb.firebaseio.com",
     projectId: "seu-projeto",
     appId: "..."
   };
   ```

5. Vá em **Realtime Database → Rules**, apague o conteúdo, cole o do arquivo `database.rules.json` e clique em **Publish**.

Recarregue o app. O aviso amarelo some e aparece "Lista compartilhada: online" com uma bolinha verde.

## Uso no dia a dia

1. Na primeira vez o app pergunta a **loja** e o **solicitante**. Depois, procure o produto e toque em **+ Repor**.
2. Digite a quantidade e toque em **Adicionar**. Para corrigir depois, use **−**, **+** ou digite o número dentro de **Reposição**.
3. Em **Reposição**, toque em **Gerar PDF** e depois em **Enviar pelo WhatsApp**. No computador, use **Baixar PDF** e anexe o arquivo no WhatsApp Web.
4. Depois de enviar o pedido, toque em **Limpar lista**. Isso apaga só a lista daquela loja, para todos que usam essa loja.

Os dados ficam no Firebase em `reposicao/lojas/<loja>/itens` (`shopping`, `16-de-maio`, `aroma-rosa`). Para incluir uma loja nova, ela precisa ser adicionada no `index.html` (lista `LOJAS`) e nas regras.

## Segurança

A configuração do Firebase fica visível no código, o que é normal em apps web. O login anônimo e as regras impedem gravações fora do formato do app. Mesmo assim, **qualquer pessoa com o link** consegue ver e alterar a lista. Para restringir a quem tem senha, o próximo passo é trocar o login anônimo por login com e-mail.

## Limitações desta versão

- **Código de barras:** a revista não traz código de barras. O campo existe no cadastro (`ean` no `catalogo.json`) e aparece na ficha como "não informado".
- **Fotos:** as miniaturas foram recortadas das fotos da revista.
  - Nas embalagens de presente (pág. 5), a foto é um recorte da foto em grupo.
  - Nos produtos de cor (bases, batons), a foto é a do produto e não a do tom.
  - 4 itens estão sem foto: 171353, 242526 e 242220 (pág. 29 da revista 15/2026 veio com defeito no PDF) e 102416 (sem foto legível).
- **Novo ciclo:** basta trocar `catalogo.json` e `fotos.json`. Os dois são gerados juntando o PDF da revista nova com as revistas anteriores, então nenhum produto antigo some.
