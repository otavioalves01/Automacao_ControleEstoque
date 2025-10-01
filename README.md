# Controle de Estoque Automático

Este projeto simula um sistema de **controle de estoque** utilizando **Excel Online, Power Automate e Power Apps**.  
O objetivo é automatizar o alerta de produtos com estoque baixo e permitir a inserção e edição de produtos de forma intuitiva.

## Tecnologias utilizadas

- **Excel Online**: armazenamento dos produtos e informações de estoque.  
- **Power Automate**: fluxo que verifica diariamente os produtos abaixo do estoque mínimo e envia um e-mail automático de alerta.  
- **Power Apps**: aplicativo para inserir e editar produtos na planilha sem precisar abrir o Excel.

## Funcionamento

1. A planilha contém colunas como:
   - Código do Produto
   - Produto
   - Tamanho
   - Estoque Atual
   - Estoque Mínimo

2. O **Power Automate**:
   - Roda diariamente em horário programado (por exemplo, 9h).  
   - Lê as linhas da tabela do Excel.  
   - Verifica quais produtos estão com **estoque abaixo do mínimo**.  
   - Adiciona esses produtos a uma variável.  
   - Envia um **e-mail automático** listando os itens abaixo do estoque mínimo.

3. O **Power Apps**:
   - Permite **inserir novos produtos** e **editar produtos existentes** de forma simples.  
   - Atualiza automaticamente a planilha no OneDrive, que serve de base para o fluxo do Power Automate.
