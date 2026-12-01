# Compras do Restaurante

App simples para celular que acompanha o ciclo semanal de compras de um restaurante:

| Dia | Aba | O que fazer |
|---|---|---|
| Todo dia | Requisição | Lançar o que saiu do estoque |
| Quarta, fim do expediente | Contagem | Contar a loja |
| Quinta | Pedido | Conferir a sugestão, ajustar e registrar o pedido |
| Sexta | Receber | Confirmar o que chegou |

O pedido cobre a semana de segunda a sexta: **média de consumo da semana + estoque de segurança − contagem − pedidos ainda a chegar**.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `compras-restaurante`) e envie todos os arquivos desta pasta.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Aguarde um minuto. O endereço será `https://SEU-USUARIO.github.io/compras-restaurante/`.

## Instalar no celular

- **Android (Chrome):** menu ⋮ → *Instalar app* / *Adicionar à tela inicial*.
- **iPhone (Safari):** botão compartilhar → *Adicionar à Tela de Início*.

Depois de aberto uma vez, funciona offline.

## Seus dados

Tudo fica salvo **somente no navegador do aparelho** (localStorage). Não há servidor nem conta.
Use **Produtos → Exportar** de vez em quando para gerar um backup `.json`; **Importar** soma o backup aos dados atuais.
Atenção: limpar os dados do navegador apaga o histórico.

## Arquivos

- `index.html` — o app (HTML, CSS e JS em um único arquivo)
- `manifest.webmanifest`, `icons/` — instalação como app
- `sw.js` — funcionamento offline
