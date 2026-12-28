---
title: "Gerador diesel consumindo mais combustível do que antes: começar pelos litros por hora"
date: "2026-12-28"
excerpt: "Uma conta de combustível que sobe 15 ou 20 por cento raramente significa motor desgastado. Este guia parte dos litros por hora que o grupo deveria consumir na carga real e percorre a carga, a marcha em vazio, a restrição de admissão, os vazamentos de turbo, o retorno dos injetores, a temperatura do arrefecimento, a densidade do gasóleo e os vazamentos, com as medições que separam uma variação normal de uma falha real."
image: "/images/blog/diesel-generator-fuel-consumption-rising.jpg"
---

![Grupo gerador diesel insonorizado com painel de controlo na face frontal, sobre o piso pintado da oficina](/images/blog/diesel-generator-fuel-consumption-rising.jpg)

A reclamação chega quase igual de todos os locais: o depósito é enchido mais vezes do que no ano passado, o registo de combustível mostra um salto de 15, 20, por vezes 30 por cento, e no resto o grupo arranca e suporta a carga como sempre. A partir daí a conversa toma um de dois caminhos: ou o motor é declarado «gasto» e é orçamentada uma reparação geral, ou alguém «aperta a bomba» «para trabalhar melhor», que é o único ajuste que garante piorar o consumo.

Vemos os dois extremos em grupos fabricados na nossa fábrica de Yangzhou, e a maioria das reclamações de consumo alto acaba em algo muito mais barato: uma carga que cresceu de facto, um horímetro que foi somando horas em vazio, um filtro de ar entupido, uma mangueira de sobrealimentação rota, um injetor a devolver o triplo do seu retorno normal, ou um termostato que ficou aberto desde a última troca de anticongelante. O consumo de combustível é um dos poucos sintomas de um gerador que se resolve com aritmética antes de se pegar numa chave.

## Comece pelo valor que o grupo deveria dar

Todo o diesel tem um consumo específico, normalmente em gramas por quilowatt-hora à carga nominal. Para motores de geração industriais da classe usada em grupos de 50 a 1000 kW, uma faixa realista é cerca de 200–215 g/kWh a plena carga, subindo para 230–260 g/kWh a um quarto de carga, porque as perdas fixas — ventoinha, bomba de óleo, bomba de água, excitação — não diminuem com a carga.

Passe para litros com densidade de cerca de 0,84 kg/L, habitual no gasóleo de inverno na maioria dos mercados:

| Carga (% da potência nominal) | Consumo específico (g/kWh) | Litros por hora, grupo de 200 kW | Litros por hora, grupo de 500 kW |
|---|---|---|---|
| 100 % | ~205 | ~49 | ~122 |
| 75 % | ~210 | ~38 | ~94 |
| 50 % | ~220 | ~26 | ~66 |
| 25 % | ~245 | ~15 | ~37 |
| Sem carga | — | ~6–9 | ~12–18 |

Duas linhas desta tabela explicam quase todos os aumentos «repentinos». Primeiro, um grupo que trabalhava a 80 % e agora trabalha a 40 % consome bastante mais por quilowatt-hora, mesmo que os litros por hora baixem; muitos locais comparam litros por hora entre anos em que a carga mudou e concluem que o motor ficou bebado. Segundo, o vazio não é gratuito: um grupo de 500 kW ao ralenti durante uma hora ainda queima 12 a 18 litros, e um grupo de reserva testado semanalmente em vazio soma centenas de litros por ano sem trabalho útil.

Se o contador indicar 42 000 kWh no mês passado e o depósito tiver levado 9 800 litros, são 233 g/kWh com carga média muito abaixo da nominal — normal num grupo pouco carregado. Se o mesmo grupo marcar 260 g/kWh com carga média de 70 %, algo está errado e o resto deste artigo aplica-se.

## Meça o combustível, não o indicador

O indicador de nível da maioria dos depósitos de base é um flutuador num depósito raso, não um instrumento de medida. Dois métodos dão números fiáveis:

- **Enchimento entre marcas.** Encha até à mesma marca, trabalhe um período definido — pelo menos 30 a 50 horas de marcha, ou uma semana completa em potência contínua — e volte a encher até à mesma marca na mesma bomba, lendo os litros na bomba e não no depósito. Registe o horímetro e o contador de kWh no início e no fim.
- **Um depósito diário pequeno ou recipiente calibrado.** Onde o depósito principal é partilhado com outros equipamentos, um depósito diário de 200 litros com régua é mais fiável do que qualquer totalizador.

Corrija os litros em temperatura se a diferença contar. O gasóleo dilata cerca de 0,07–0,08 por cento por grau Celsius: 20 °C entre uma entrega noturna e um enchimento ao meio-dia são cerca de 1,5 % do volume — suficiente para esconder uma falha real de 5 %, insuficiente para explicar 25 %.

## Depois verifique o que mudou à volta do motor

Antes de tocar no sistema de combustível, confirme quatro factos externos. Cada um pode deslocar o registo em 10–20 % com um motor perfeitamente são.

### A carga em si

Compare a leitura de kWh com o combustível usado, e a carga atual do local com a do ano passado. Novos equipamentos de climatização, uma linha de produção acrescentada, uma segunda câmara frigorífica, um compressor maior ou uma caldeira elétrica antes a gás sobem a carga média — e em carga parcial o consumo específico sobe com ela. Uma pinça amperimétrica em cada fase, à mesma hora do dia, registada durante uma semana, vale mais do que qualquer opinião sobre se o local «parece» mais ocupado.

Separe também kW de kVA. Um grupo de 500 kVA a fator de potência 0,8 entrega 400 kW. Se o fator de potência do local desceu — mais cargas eletrónicas, motores em vazio, transformadores sobredimensionados — a corrente sobe para o mesmo trabalho útil, as perdas em cabo e alternador crescem com o quadrado da corrente e o motor esforça-se mais para os mesmos kW. Um compensador de reativa costuma pagar-se só com a poupança de combustível em locais abaixo de 0,85.

### Horas de marcha e tempo em vazio

Contraste o horímetro com o contador de kWh. Se as horas subiram 30 % enquanto os kWh subiram 5 %, o grupo passou esse tempo extra em carga leve ou em vazio, e o consumo por kWh tem de subir. Os testes semanais, os períodos de arrefecimento após largar carga e o hábito de arrancar «por segurança» uma hora antes de a carga chegar entram todos aqui.

### Temperatura ambiente e estação

O ar de admissão frio é mais denso e a combustão ligeiramente melhor, mas o combustível frio é mais viscoso, o lubrificante frio custa mais a bombear e as misturas de inverno têm menos calorias por litro do que as de verão. Uma variação sazonal de 5 % é normal. Um aumento de 20 % que começa na primeira semana fria e nunca recua não é sazonal.

### O que o grupo faz realmente

O regime conta. Um grupo de reserva com 200 horas por ano a 60 % de carga e um grupo de potência contínua com 6 000 horas a 75 % têm perfis de consumo completamente diferentes, e um grupo que passou silenciosamente de reserva a potência contínua porque a rede ficou pouco fiável mostrará um grande aumento anual sem qualquer falha.

## As cinco causas do lado do motor que vale testar

Quando a aritmética aponta para o motor e não para o local, a ordem seguinte elimina primeiro o mais barato e frequente.

### 1. Restrição de admissão

Um filtro sujo eleva a depressão de admissão, enriquece a mistura, sobe a temperatura de escape e custa combustível. A maioria dos motores admite cerca de 6 kPa de restrição, e o indicador de entupimento existe exatamente para isso. Substitua o elemento de papel em vez de o soprar repetidamente: após duas ou três limpezas o meio deixa passar pó e a leitura engana. Em grupos sobrealimentados, verifique a tubagem entre filtro e compressor quanto a mangueira colapsada ou pano esquecido na manutenção — ambos aparecem mais vezes do que se espera.

### 2. Fugas de sobrealimentação e contrapressão de escape

Uma mangueira de ar de carga rota, uma abraçadeira solta, um intercooler com fuga ou uma junta de coletor fissurada deixam escapar a sobrealimentação, e o motor trabalha rico em carga: fumo negro, escape mais quente e mais combustível para os mesmos kW. A contrapressão de escape acima do limite do fabricante — normalmente cerca de 6,7 kPa — produz o mesmo efeito do outro lado, e costuma dever-se a um silencioso dimensionado para um grupo menor, a um troço horizontal longo ou a uma tampa de chuva fechada.

### 3. Estado dos injetores e caudal de retorno

Bicos gastos pulverizam mal, e combustível mal atomizado queima tarde. Duas medições resolvem:

- **Teste de retorno.** Ligue tubos transparentes às portas de retorno dos injetores e trabalhe um tempo fixo ao ralenti e à carga nominal. Um injetor gasto devolve várias vezes o volume de um são, e esse excesso é combustível pago e nunca queimado.
- **Equilíbrio de cilindros.** Meça a temperatura das portas de escape ou use a função de corte de cilindros do controlador: um cilindro fraco mostra temperatura de escape mais baixa e regulação de bomba mais alta.

O sintoma companheiro é a diluição do óleo com gasóleo: se o nível de óleo sobe entre trocas e o óleo cheira a diesel, os injetores ou a bomba de transferência estão a passar combustível para o cárter. É ao mesmo tempo falha de consumo e de desgaste, e tem de ser resolvido antes do próximo intervalo de troca de óleo.

### 4. Avanço da injeção e ajustes do regulador

Um avanço atrasado eleva a temperatura de escape, escurece o fumo e custa combustível; um avançado aumenta a pressão no cilindro e o ruído. Nenhum deve ser ajustado por intuição. Se a bomba foi aberta para trocar vedantes ou o acoplamento foi mexido, o avanço tem de ser verificado pelo procedimento do fabricante. Do mesmo modo, um regulador afinado para segurar a frequência à custa de mistura rica, ou um droop alterado «para pegar carga mais depressa», custam combustível continuamente.

### 5. Temperatura de arrefecimento

Um motor a trabalhar abaixo da sua faixa normal de líquido — tipicamente 75–90 °C — consome mais, desgasta-se mais depressa e forma depósitos. Um termostato preso aberto, um termostato retirado «para os trópicos», um radiador sobredimensionado ou um sensor de temperatura avariado mantêm o motor frio. Verifique a temperatura real com um termómetro de infravermelhos na mangueira superior e compare com o indicador; uma discrepância de 15 °C é frequente e diz em qual confiar.

## Qualidade e densidade do combustível, e a fuga que não se vê

O combustível é vendido por volume mas trabalha por massa. Uma mistura de inverno, um gasóleo muito aditivado ou um lote com mais água do que o separador consegue retirar mudam os litros necessários para os mesmos kWh. A água também corrói o interior dos injetores e reduz a energia entregue; um local que acabou de mudar de fornecedor e vê o consumo subir deve tirar uma amostra e verificar densidade, teor de água e enxofre antes de qualquer trabalho mecânico.

As fugas merecem nota própria. Um pingar num racor, um purgador de filtro a escorrer, uma mangueira de retorno ressequida ou uma soldadura porosa do depósito perdem litros que nunca chegam ao cilindro e, no pior caso, são risco de incêndio junto a um coletor quente. Percorra o circuito com uma lanterna após uma marcha em carga, procure manchas húmidas e cheiro a gasóleo e verifique o tabuleiro. Uma fuga que aparece como consumo crescente mas não deixa poça costuma estar na linha de retorno, onde o combustível volta ao depósito e o nível parece correto.

## Tabela de diagnóstico breve

| O que se observa | O que medir | Causa mais provável |
|---|---|---|
| Litros por hora sobem e kWh sobem em proporção | Contador de kWh, levantamento de carga | A carga cresceu mesmo — não é falha |
| Litros por hora sobem, kWh parados, muitas horas | Horímetro frente a kWh | Marcha em vazio ou carga leve |
| Fumo negro em carga, escape quente | Pressão de turbo, restrição de admissão | Fuga de turbo, filtro sujo, contrapressão de escape |
| Ralenti irregular, um cilindro frio, nível de óleo sobe | Teste de retorno, temperaturas de escape | Desgaste de injetores ou vedante da bomba de transferência |
| Consumo alto após reparar bomba ou acoplamento | Avanço segundo o fabricante | Avanço não reposto |
| O líquido nunca chega a 80 °C | Termómetro de infravermelhos na mangueira superior | Termostato aberto ou sensor avariado |
| Consumo alto após mudar de fornecedor | Amostra: densidade, água, enxofre | Qualidade do combustível ou mistura de inverno |
| Cheiro a gasóleo, racores húmidos, sem poça | Linha de retorno e soldaduras do depósito | Fuga no caminho de retorno |

## Resolva primeiro a segurança, depois persiga as percentagens

Dois achados param o diagnóstico de imediato. Uma fuga de combustível sobre um componente de escape quente ou perto dele, e um depósito húmido numa soldadura, são risco de incêndio e têm de ser tratados antes de qualquer trabalho de eficiência. Um motor com nível de óleo a subir e diluição de gasóleo não deve fazer ciclos longos até os injetores serem testados, porque o óleo diluído acelera o desgaste de casquilhos muito mais do que o combustível custa.

Tudo o resto percorre-se na ordem acima, e a maioria dos locais descobre que dois pontos — uma carga que cresceu e um filtro de ar nunca substituído segundo o plano — explicam todo o aumento. Um registo de uma página com litros de enchimento, horímetro, kWh e carga média transforma a reclamação do ano seguinte numa verificação de cinco minutos. A parte preventiva dessa rotina está na nossa [lista mensal de manutenção](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/), e as falhas do lado do combustível que quase sempre começam com água ou ar na linha são tratadas em [água no gasóleo](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
