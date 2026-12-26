---
title: "Gerador diesel: tensão oscila ou cai sob carga — uma ordem prática de diagnóstico"
date: "2026-12-26"
excerpt: "Tensão instável num gerador diesel é quase sempre atribuída ao regulador AVR, mas o AVR é apenas uma de sete causas possíveis. Este guia fixa uma ordem de medição: os dois pontos certos de medida, a «prova de frequência», o ramo do motor, o ramo de excitação, o ramo da carga e a forma de onda, com as tolerâncias que decidem se o grupo tem realmente um defeito."
image: "/images/blog/generator-voltage-fluctuation.jpg"
---

![Grupo gerador diesel de tipo aberto com motor, alternador e armário de comando sobre a base numa oficina de montagem](/images/blog/generator-voltage-fluctuation.jpg)

A queixa chega todas as semanas com as mesmas palavras, mas descreve dois defeitos diferentes. Por vezes é movimento: as lâmpadas da oficina sobem e descem ao longo do dia, o ponteiro do voltímetro nunca assenta e um registador mostra uma oscilação lenta entre 388 e 412 V num grupo de 400 V nominais. Por vezes é um afundamento: a tensão fica exatamente em 400 V até um compressor ou um posto de soldadura arrancar, cai durante um ou dois segundos e volta a subir. A primeira queixa é um problema de regulação. A segunda costuma ser um problema de carga ou de reserva de excitação. Confundem-se porque ambas são contadas como «a tensão não está estável» e porque a ambas se responde muitas vezes mudando o AVR.

Substituímos menos AVR do que os clientes esperam. Nos relatórios de pós-venda de grupos montados na nossa fábrica de Yangzhou, a tensão instável acaba quase sempre num borne de medição solto, uma escova gasta, uma linha de combustível que aspira ar, uma fase sobrecarregada ou um cabo que sempre foi fino demais para a distância. Trocar o AVR esconde o sintoma durante alguns dias quando a causa real é um borne intermitente, e é por isso que a mesma queixa regressa depois da estação das chuvas seguinte.

O que se segue é a ordem que usamos em obra, na sequência que elimina o maior número de causas com o menor trabalho. Pressupõe um grupo trifásico de 400/230 V e 50 Hz, mas a lógica serve para máquinas de 380 V, 415 V e 60 Hz.

## Como se comporta de facto um grupo saudável

Antes de chamar defeito a alguma coisa, vale a pena acordar os números que um grupo saudável produz. Com regulador de velocidade eletrónico e AVR a funcionar:

- **Regime permanente com carga constante:** tensão de linha dentro de cerca de ±1–2 % do nominal, e confortavelmente dentro dos ±5 % que a maioria dos contratos de fornecimento aceita.
- **Frequência:** dentro de ±0,5 % do nominal, ou seja 49,75–50,25 Hz num grupo de 50 Hz. Um regulador mecânico pode admitir um pouco mais num degrau de carga, mas deve assentar em poucos segundos.
- **Afundamento momentâneo no arranque direto de um motor:** uma queda de cerca de 10–25 % da tensão nominal, recuperada em um a dois segundos. Um afundamento nessa faixa é física normal, não um defeito.
- **Equilíbrio entre fases:** tensões de fase dentro de cerca de 1–2 % entre si, com correntes de fase semelhantes.

Se a instalação não consegue enunciar estes limites, a discussão sobre se o grupo tem defeito nunca termina. Um registo de comissionamento com estas quatro leituras sob carga conhecida vale mais do que qualquer opinião posterior.

## Passo 1 — Medir em dois pontos, não num

A tarde mais perdida é a que se gasta a testar um gerador que nunca foi o problema. Meça a tensão nos bornes do gerador e novamente na carga, no mesmo instante e com a mesma carga.

Se a tensão nos bornes está estável e a da carga cai, o gerador está a regular corretamente e o defeito está na entrega: secção do cabo face ao comprimento, terminais subdimensionados, condutores de alumínio sobre barras de cobre sem interface bimetálica, ou um troço longo com corrente elevada onde uma queda de dois a três por cento passa a cintilação visível. A queda no alimentador deve ficar abaixo de cerca de 3 % a plena carga e abaixo de 5 % mesmo em troços longos. Meça a queda, não a estime, e meça-a com carga real em vez de em vazio.

Se as duas leituras se movem juntas, o gerador ou a sua excitação estão envolvidos, e aplicam-se os passos seguintes.

## Passo 2 — A frequência divide o defeito em dois

Um instrumento que mostre tensão e frequência ao mesmo tempo resolve depressa a pergunta seguinte, e é a pergunta que decide se se chama um mecânico ou um eletricista.

| O que o instrumento mostra | Onde está quase sempre o defeito |
|---|---|
| Tensão e frequência movem-se juntas | Regime do motor: alimentação de combustível, regulador, atuador |
| Frequência estável, tensão a mover-se | Excitação: AVR, escovas, excitatriz, cablagem de medição |
| A tensão cai só no instante de aplicar carga | Corrente de arranque, cabo, reserva do alternador |
| Uma fase baixa e as outras duas estáveis | Repartição de carga, enrolamento ou ligação de fase |
| Tensão alta em vazio, correta com carga | Ajuste de medição ou de estatismo, por vezes um AVR a falhar |

A tensão e a frequência estão ligadas ao regime do motor, portanto se ambas oscilam o alternador está apenas a reportar fielmente um problema de velocidade. Se a frequência está firme enquanto o voltímetro deriva, o motor mantém o regime e ao alternador simplesmente não se diz o que fazer.

## Passo 3 — O ramo do motor: oscilação, ar e combustível

Um grupo que oscila com carga baixa e assenta sob carga está normalmente a aspirar ar para o sistema de combustível. Percorra o lado de aspiração: linhas de combustível, corpos dos pré-filtros, vedantes da bomba manual de escorvamento e o anel do cabeçote do filtro que foi reutilizado uma vez a mais. Um filtro parcialmente entupido comporta-se da mesma forma com caudal baixo e pior com caudal alto, por isso verifique os dois regimes.

Para além do combustível, examine o regulador. Um regulador eletrónico com sensor de rotação sujo, ligação do atuador solta ou ganho demasiado alto vai oscilar com carga baixa e suavizar à medida que a carga sobe. Nos reguladores mecânicos, verifique a folga das ligações e o nível de óleo no corpo do regulador. Em grupos em paralelo, um estatismo que nunca foi igualado às outras máquinas manifesta-se como uma troca lenta de tensão e frequência entre os grupos, que se parece exatamente com um problema de AVR até se observar a partilha de carga.

## Passo 4 — O ramo de excitação, por ordem de probabilidade

Quando a frequência está estável e a tensão não, a causa está na cadeia de excitação: fios de medição, AVR, escovas, excitatriz, retificador rotativo e, por fim, os enrolamentos.

**A cablagem de medição** é onde encontramos mais defeitos do que em qualquer outro ponto. O AVR mede a saída do alternador por um par de fios frequentemente instalados dentro da caixa de bornes, e um terminal mal comprimido ou um parafuso que aquece há dois anos produzem exatamente o sintoma que o cliente descreve como «o AVR foi-se»: horas estável, depois um degrau, depois estável outra vez. Verifique os fios de medição nas duas pontas, confirme que estão nos bornes corretos para a tensão com que o grupo está ligado e verifique a queda de tensão no próprio circuito de medição.

**O AVR** vem a seguir. Os trimmers de estabilidade e de estatismo falham de facto, e um trimmer que derivou torna a tensão lenta a assentar depois de uma variação de carga. Substituir por uma unidade em bom estado é um teste legítimo, mas só depois de verificar a cablagem de medição e as escovas; caso contrário, a unidade nova herda o mesmo defeito.

**As escovas**, nos alternadores com escovas, são um consumível que se comporta como um defeito de regulação. Escovas gastas até metade do comprimento original, uma mola que perdeu tensão, um anel coletor com película irregular ou uma escova que não assenta em toda a face dão tensão correta com uma carga e errada com outra. Observe os anéis com o grupo parado e as faces das escovas, procurando lascas ou brilho de espelho num único ponto.

**A excitatriz e o retificador rotativo** vêm depois. Um díodo em falha no retificador rotativo costuma mostrar-se como tensão baixa e cada vez mais instável à medida que a carga sobe, e encontra-se testando os díodos, não trocando o regulador.

**Os enrolamentos** ficam por último porque são os menos prováveis e os mais caros de condenar. Um ensaio de resistência de isolamento com o grupo parado, comparado com o registo de comissionamento, indica se entrou humidade na máquina. Um enrolamento que absorveu humidade depois de uma paragem longa regula mal e pode perder por completo o seu magnetismo residual.

## Passo 5 — Nenhuma tensão depois de uma paragem longa

Este é um defeito diferente com o mesmo nome. Um alternador sem escovas parado durante meses pode perder o magnetismo residual e então não produz nada quando o motor arranca, faça o AVR o que fizer. Confirme que o grupo está à velocidade nominal, que o disjuntor de saída está fechado e que o AVR tem alimentação; depois magnetize o campo segundo o procedimento do fabricante do alternador. A magnetização restaura o campo, mas se tiver de ser repetida todos os anos, a tarefa real é um procedimento de secagem e uma verificação do isolamento da máquina, não outra magnetização.

## Passo 6 — Tensão que só cai quando a carga chega

Um grupo que segura a tensão perfeitamente em vazio e afunda sob carga, recuperando quando a carga é retirada, está a falar de reserva e não de regulação.

Comece pela carga. Um motor de arranque direto puxa entre cinco e sete vezes a sua corrente nominal durante uma fração de segundo, e um grupo dimensionado apenas para a carga de regime mostrará esse pico como um afundamento profundo. Arrancadores suaves, arranque estrela-triângulo e variadores de frequência reduzem o pico e, com ele, o afundamento, e são normalmente mais baratos do que um alternador maior.

Verifique depois o alimentador, porque um cabo que está no limite com a corrente de regime pode ficar muito acima dos seus limites durante um arranque. Depois olhe para a máquina: um alternador cujo tamanho foi ajustado ao limite dos kW do motor segura a tensão com carga constante e tem dificuldade no arranque de motores, simplesmente porque a sua potência de curto-circuito e reatância subtransitória estão dimensionadas para o regime de trabalho. Um grupo com um alternador de tamanho superior ao que o motor estritamente exige arranca mais suavemente com o mesmo motor, e é por isso que alguns compradores especificam o tamanho do alternador separadamente da potência do motor.

Por fim, confirme a carga face ao regime nominal. Um grupo de 400 V carregado acima do regime principal afunda porque lhe pedem mais do que foi vendido para dar. Meça a corrente nas três fases com alicate, some os kW e compare com a placa de características, não com o número da encomenda.

## Passo 7 — Forma de onda, harmónicas e neutro

As cargas modernas distorcem a tensão sem que o grupo tenha defeito. Variadores de frequência, retificadores de UPS, drivers LED e inversores de soldadura consomem corrente em impulsos curtos, e o achatamento resultante aparece num medidor comum como uma tensão que nunca chega bem ao pico. Trabalhe com um medidor de valor eficaz verdadeiro e, se a onda estiver visivelmente distorcida, trate a leitura como sintoma da carga e não da máquina.

Num sistema trifásico de quatro fios, cargas eletrónicas monofásicas podem elevar a corrente de neutro acima do que uma verificação superficial espera. Um neutro quente, um borne descolorado ou uma tensão que difere entre fases apenas quando o equipamento de escritório está a funcionar apontam para a distribuição e não para a geração. Reequilibre a carga monofásica entre as fases antes de mexer no alternador.

## Uma folha de registo que fecha a discussão

Cada um destes ramos fecha-se mais facilmente com dados tomados ao mesmo tempo. A folha que pedimos aos clientes tem oito linhas: data e horas de funcionamento; carga em kW e corrente por fase; tensão por fase nos bornes; tensão no fim da carga; frequência; se a leitura foi feita em vazio, a carga parcial ou a plena carga; temperatura ambiente; e qualquer reparação recente. Dois conjuntos de leituras, um antes e outro depois de uma alteração, transformam uma discussão de duas semanas numa única visita.

## Reparar, ajustar ou especificar de outra forma

O diagnóstico termina numa de três respostas. É um defeito, e substitui-se um borne, uma escova, um filtro ou um díodo. É um ajuste, e a estabilidade do AVR, o ganho do regulador ou o estatismo são corrigidos contra uma carga de banco. Ou é uma especificação que não corresponde ao serviço, e a resposta honesta é que a instalação precisa de um alternador de tamanho superior, de um alimentador mais curto ou de um arranque mais suave, e não de outro regulador.

Preferimos dar ao cliente a terceira resposta do que vender um quarto AVR. Os grupos montados na nossa fábrica de Yangzhou são entregues com um registo de tensão, frequência e carga tomado sob carga conhecida, e é contra esse registo que se mede qualquer queixa posterior. Se o seu grupo apresenta um problema de tensão, envie-nos a carga com que aparece, as duas leituras — bornes e fim da carga — e a frequência no mesmo instante; normalmente conseguimos dizer em que ramo da sequência trabalhar antes de alguém viajar para a instalação. [Get a Quote](/contact)
