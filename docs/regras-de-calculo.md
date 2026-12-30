# Regras de cálculo

[Voltar ao início](../README.md)

- **Faturamento:** só notas autorizadas. Canceladas e substituídas aparecem nas listas, riscadas, e ficam fora das somas. Na substituição, vale a nota substituta.
- **Competência:** mês do campo de competência da DPS.
- **Retenções:** o total é o que consta no XML. Se ele não vier, é a soma das retenções detalhadas.
- **PIS, COFINS e CSLL retidos:** no leiaute vigente, o XML traz a soma dos três em um campo só. O sistema separa quando a soma corresponde exatamente às alíquotas legais (0,65%, 3% e 1%) e informa que fez isso. Quando não corresponde, mostra o valor em conjunto e gera um alerta, sem inventar a separação.
- **PIS e COFINS no dashboard:** débito próprio do prestador; o valor retido aparece embaixo. Como a retenção antecipa o débito próprio, os dois não são somados em "Tributos destacados".
- **IRRF, INSS e CSLL:** o XML não informa base nem alíquota. O relatório mostra o valor do serviço e a alíquota efetiva.
- **Tributos destacados não são tributos recolhidos.** O sistema não acompanha guias pagas.
- **Tomador sem nome no XML:** aparece como "NÃO INFORMADO NO XML".

## Leitura do XML

- Valores são guardados em centavos inteiros. Um campo ausente no XML fica vazio, o que é diferente de zero.
- A chave de acesso identifica a nota. A situação é recalculada a partir dos eventos de cancelamento e substituição.
- São aceitos os nomes de campos da versão 1.01 do leiaute nacional e os da Nota Técnica 009, além do CNPJ alfanumérico.
- A assinatura digital do XML não é verificada.
