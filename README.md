# Leis da Calculadora IRRF (PREVPLAN)

Este repositório guarda só o arquivo `regras.json`: as tabelas do IRRF, do INSS e da contribuição ao PREVPLAN, cada uma com o mês em que entra em vigor. Não há nenhum dado pessoal aqui.

A Calculadora IRRF busca este arquivo toda vez que é aberta com internet. Se houver uma versão mais nova e válida, passa a usá-la a partir do mês de vigência de cada lei. Se não houver mudança, continua igual.

## Como atualizar quando uma lei muda
1. Acrescente um novo item em `periodos` (tabelas mensais) com `desde` = mês em que a lei entra em vigor (AAAA-MM), ou um novo ano em `anos` (declaração anual).
2. Nunca apague períodos antigos: eles servem para recalcular meses passados.
3. Atualize `versao` e `conferido_em` com a data de hoje (AAAA-MM-DD).
4. A calculadora recusa o arquivo se ele tiver erro (faixas fora de ordem, tabela que não fecha, valor fora do esperado) e continua com as leis que já tinha.

Mesmo sem mudança de lei, atualize `conferido_em` depois de cada conferência mensal: a calculadora avisa quando as leis não são conferidas há mais de 45 dias.