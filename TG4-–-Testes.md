Técnica Caixa-Preta:

**Válidas, Inválidas, Saídas**

   - Válidas:<br />
     mtInValorMedicao: 0 - ∞ (Valores positivos, incluindo o zero);<br />
     Mês: 1-3, 4-6, 7-9, 10-12;

   - Inválidas:<br />
     mtInValorMedicao: Valores negativos, pois não há como o custo ser negativo;<br />
     Mês: Obtidos pelas datas definidas no computador, então sempre válidos;

   - Saída:<br />
     mtOutValorFatura = (((0.8 * multiplicadorTarifa) * mtInValorMedicao) * (1 - descontoConsumo));

<br />

**Casos de Teste**

![image](https://github.com/riquees2/EngenhariaDeSoftware/assets/83054031/3b4565ac-cdd0-446e-9b51-a17e0db181a4)

Onde:<br />
Entrada = mtInValorMedicao;<br />
Saída Esperada = mtOutValorFatura (Valor da Fatura);<br />
Conta Utilizada = Valor utilizado para chegar na "Saída Esperada".
