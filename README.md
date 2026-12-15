# Caderninho de doces

App para celular que registra vendas de doces, controla quem já pagou e monta a mensagem de cobrança para o WhatsApp. Depois de instalado, funciona sem internet. Os dados ficam guardados só no próprio celular.

## Instalar no celular

Abra o link do app no navegador do celular:

- **Android (Chrome):** menu ⋮ › **Instalar app** (ou **Adicionar à tela inicial**).
- **iPhone (Safari):** botão Compartilhar › **Adicionar à Tela de Início**.

## O que tem

- **Vender:** cliente (já cadastrado ou novo), WhatsApp, data da compra, doces com preço que somam sozinhos, item avulso, total automático ou digitado, Pago ou Pendente (Pix, Dinheiro, Cartão), data combinada (atalhos para dia do vale, 5º dia útil e daqui 1 semana) e observação.
- **Vendas:** filtros Em aberto, Vencidas, Pagas e Todas; marcar como pago, cobrar, editar e excluir.
- **Clientes:** quanto cada um deve e o botão **Enviar resumo no WhatsApp**, com a mensagem pronta e a sua chave Pix.
- **Doces:** sua lista de doces e preços.
- **Ajustes:** chave Pix, dia do vale e backup (baixar, copiar e restaurar).

## Arquivos

- `index.html`: o app inteiro.
- `manifest.webmanifest` e os ícones: permitem instalar como app.
- `sw.js`: guarda o app no celular para funcionar offline.

Faça backup em **Ajustes** de vez em quando: se limpar os dados do navegador ou trocar de celular, as vendas só voltam com o backup.
