# Cardápio de Praia Interativo

Projeto de demonstração: um cardápio web interativo para restaurantes e barracas de praia, pensado para abrir pelo QR Code da mesa e entregar uma experiência melhor ao cliente.

## O problema

Muitas barracas usam QR Code que abre um PDF longo: letra pequena, rolagem infinita e zoom com o dedo para achar o prato. Na areia, com sol na tela e o garçom longe, o cliente demora a pedir e não tem como sinalizar que precisa de atendimento.

## A solução

- **Cardápio web responsivo** (abre no celular pelo QR Code, sem instalar nada):
  - Categorias com navegação rápida e **busca** pelo nome do prato.
  - Preço em destaque e leitura fácil no sol.
  - **Montar o pedido** no celular: total com taxa de serviço (10%, opcional) e couvert (opcional), com um resumo grande para mostrar ao garçom.
- **Sinalização de mesa verde/vermelho**:
  - O cliente escolhe o número da mesa e toca "Chamar garçom" → a mesa acende **verde** no painel da equipe, com o tempo de espera.
  - Sem chamado, a mesa fica **vermelha** ("não precisa") — o garçom sabe de longe quem não precisa.
  - A fila do painel é ordenada por **tempo de espera**, para organizar chamados simultâneos.
- **Plaquinha física na mesa** (complemento): lado verde = "preciso de atendimento", lado vermelho = "tudo certo" — o mesmo mecanismo dos cartões de rodízio, com o QR Code do cardápio na mesma peça.

## Como funciona

1. O cliente lê o QR Code da mesa e o cardápio abre no navegador.
2. Ele busca o prato, monta o pedido e vê o total na tela.
3. Para chamar o garçom, ele confirma o número da mesa e toca o botão verde.
4. No painel da equipe, a mesa aparece verde com o tempo de espera; ao atender, o garçom marca "Atendida" e a mesa volta ao vermelho.

## Demonstração

- Versão pública para testar: https://muse.ai/s/cardapio-de-praia-interativo-xng73xaixlpxoxjd/1DTd-hu1mtlFvtyZRZ1i78pKZGjNtDNgHZxKo0Y3rh4

Os itens e preços da demonstração são de exemplo, de um cardápio típico de praia. Ao implantar para um restaurante real, troca-se pelo cardápio oficial dele, conferido item a item.

## Sobre

Projeto criado para aprender a construir soluções com IA para problemas reais do dia a dia. É uma inspiração demonstrável, não um aplicativo terminado — nada está à venda por enquanto.
