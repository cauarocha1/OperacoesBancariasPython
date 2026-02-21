# Desafio de Código: Uso de Excel e SQL em Contexto Bancário e Mercado Financeiro

## Descrição
Uma equipe de analistas usa planilhas Excel e consultas SQL para acompanhar saldos, limites de crédito e histórico de transações dos clientes. Sua missão é criar um programa que receba o nome de um uso comum de Excel ou SQL no contexto bancário e retorne uma breve descrição desse uso.

Caso o nome informado não exista na lista de opções, o sistema deve retornar: **Tecnica desconhecida**.

## Entrada
O programa deve ler uma string com o nome de um dos usos a seguir:
- "Relatorio de juros em planilha Excel"
- "Tabela de clientes com limite de credito"
- "Consulta SQL de saldo por cliente"
- "Consulta SQL de historico de transacoes"

## Saída
O programa deve imprimir uma string com a descrição correspondente:

| Entrada | Saída |
|---------|-------|
| "Relatorio de juros em planilha Excel" | Calculo de juros sobre saldos usando colunas da planilha |
| "Tabela de clientes com limite de credito" | Lista dados de clientes e campo com limite de credito |
| "Consulta SQL de saldo por cliente" | Filtra tabela de contas para mostrar saldo de cada cliente |
| "Consulta SQL de historico de transacoes" | Usa SQL para buscar transacoes antigas de uma conta |

Se a entrada não corresponder a nenhuma das opções válidas, o programa deve imprimir: **Tecnica desconhecida**.