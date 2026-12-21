# Controle de Bolso: como publicar de graça

O app é formado só pelos arquivos desta pasta. Não há servidor nem banco de dados: cada pessoa
que abre o link guarda os próprios dados no navegador dela.

## Publicar no GitHub Pages (grátis)

1. Crie uma conta em https://github.com, se ainda não tiver.
2. Clique em **New repository**. Dê o nome `controle-de-bolso` e marque **Public**. Para usar o Pages
   de graça, o repositório precisa ser público. Os dados das pessoas continuam privados:
   o que fica público é só o código do app.
3. Na página do repositório, clique em **Add file → Upload files** e arraste todos os arquivos
   desta pasta: `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`,
   `icon-512.png` e `abertura.jpg` (a foto da tela de abertura). Depois clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em *Branch*, escolha `main` e a pasta `/ (root)`, depois
   clique em **Save**.
5. Em um ou dois minutos o app estará em `https://SEU-USUARIO.github.io/controle-de-bolso/`.
   Esse é o link para compartilhar.

## Foto da tela de abertura

A abertura usa o arquivo `abertura.jpg`, que precisa ficar na mesma pasta do `index.html`.
Use uma foto em pé (retrato), de preferência com 1080 × 1920 e menos de 300 KB, para abrir rápido.
O nome do app aparece na parte de baixo da foto, então deixe o assunto principal no meio ou no alto.
Sem o arquivo, a abertura mostra só o fundo azul com o nome.

## Instalar no celular

- **Android (Chrome):** abra o link e toque em ⋮ → **Adicionar à tela inicial** (ou **Instalar app**).
- **iPhone (Safari):** abra o link e toque em Compartilhar → **Adicionar à Tela de Início**.

Depois do primeiro acesso, o app funciona sem internet.

## Atualizar o app

Envie de novo o arquivo alterado pelo GitHub (**Add file → Upload files**). Quem já usa o app
recebe a nova versão na próxima vez que abrir com internet. Os dados de cada pessoa não
são afetados.

## Avisos importantes para quem usar

- Os dados ficam **só naquele navegador, naquele aparelho**.
- Use **Dados → Exportar backup** de vez em quando. O app lembra a cada 30 dias.
- Para passar os dados para outro aparelho, exporte o backup e use **Importar backup** no novo.
- Limpar os dados do navegador apaga o histórico de quem não tiver um backup.

## Testar no computador sem publicar

Dá para abrir o `index.html` com dois cliques. Nesse modo o app funciona, mas não fica
instalável nem offline. Para testar essas partes, rode nesta pasta:

```
python -m http.server 8765
```

Depois abra http://localhost:8765.
