---
title: "Por que um gerador a diesel dispara ou perde potência sob carga: capacidade, alimentação de combustível e partida dos motores"
date: "2026-12-02"
excerpt: "Um gerador que funciona bem em vazio, mas dispara o disjuntor, cai de tensão ou para assim que a carga é aplicada geralmente aponta para uma de quatro áreas: capacidade insuficiente, restrição de combustível ou ar, corrente de partida dos motores ou falha de excitação. Este guia as separa passo a passo."
image: "/images/blog/blog-cummins-450kw-silent.jpg"
---

![Um grupo gerador a diesel fechado e silencioso de cor laranja na oficina de montagem](/images/blog/blog-cummins-450kw-silent.jpg)

Um gerador que arranca sem problema, mas não consegue manter a carga, é um dos relatos mais frequentes que a nossa equipa de assistência ouve após a comissionamento. O conjunto funciona sozinho sem dificuldade, o controlador mostra a velocidade e a tensão corretas, mas assim que uma bomba, um compressor, um elevador ou uma linha de produção entra em funcionamento, o disjuntor dispara, a tensão cai ou o motor desacelera e para.

Este problema é diferente de um conjunto que não arranca de todo, e também difere de um conjunto que funciona mas não transfere energia para o quadro. A distinção importa porque o caminho da reparação não coincide: uma falha de arranque aponta para a bateria, o fornecimento de combustível ou o circuito de arranque; uma falha de transferência ao ATS aponta para o interruptor de transferência automática e a cablagem de comando; enquanto uma falha do lado da carga aponta para a capacidade, a alimentação de combustível, a corrente de arranque dos motores ou o sistema de excitação do alternador.

Este guia segue a forma como os nossos engenheiros separam as causas no local: primeiro determina-se se a falha aparece apenas quando a carga é aplicada, depois separa-se a capacidade da restrição de combustível/ar e da excitação elétrica e, por fim, listam-se as leituras que devem ser registadas antes de um técnico abrir o motor ou o alternador. Os trabalhos no sistema de combustível, no circuito de excitação e no disjuntor de saída principal devem ser realizados por um técnico qualificado, seguindo os procedimentos de bloqueio e desconexão.

## 1. Leia o sintoma antes de culpar o motor

A primeira distinção útil é o que realmente acontece quando a carga chega:

1. **Tensão e frequência normais em vazio, que caem juntas com a carga:** a velocidade do motor e a tensão movem-se em conjunto, o que geralmente aponta para restrição de combustível ou ar, resposta do regulador de velocidade ou para o conjunto estar fora da sua faixa estável de saída.
2. **Frequência estável, mas tensão que cai ou colapsa:** a velocidade do motor mantém-se e apenas a saída elétrica enfraquece, o que aponta para o alternador, o regulador de tensão (AVR), as escovas ou o enrolamento.
3. **O disjuntor dispara no instante em que um motor grande arranca:** o conjunto pode estar corretamente dimensionado para a carga contínua, mas não suporta a corrente de arranque desse motor, ou a definição de proteção do disjuntor é demasiado apertada.
4. **O motor desacelera, fuma ou para sob carga:** a combustão e a alimentação de combustível não conseguem acompanhar a potência exigida.

Registar qual destes casos se observa já reduz a pesquisa a um ou dois sistemas, em vez de retirar filtros, injetores e alternador um após o outro.

## 2. Compare a carga real conectada com a capacidade nominal

Muitas falhas do lado da carga não são uma avaria da máquina: a carga ultrapassa mesmo o que o conjunto selecionado consegue levar.

Ao rever a capacidade, contam-se dois números e não um:

- **Carga contínua de trabalho:** o total em kW contínuos consumido por iluminação, aquecedores, computadores e motores em funcionamento, comparado com a potência prime ou standby do conjunto.
- **kVA de arranque dos motores:** os motores consomem várias vezes a sua corrente de funcionamento durante a primeira fração de segundo, enquanto o rotor acelera. Um conjunto dimensionado apenas para os kW contínuos pode ficar aquém dessa corrente de arranque.

Alguns pontos de dimensionamento que importam no local:

- **Regime de potência:** um conjunto standby é dimensionado para interrupções breves, enquanto um conjunto prime deve levar carga variável durante longas horas de funcionamento. Misturar os dois regimes cria expectativas que o nominal não consegue cumprir. A diferença entre ambos é explicada no nosso guia sobre [potência standby e prime a 550 kW](/blog/standby-vs-prime-at-550kw-choosing-the-duty-that-matches/).
- **Arranque simultâneo:** vários motores grandes a arrancar ao mesmo tempo somam as suas correntes de arranque, mesmo que a carga contínua pareça modesta.
- **Diversidade de carga:** nem todos os aparelhos trabalham no seu nominal o tempo todo, mas o motor mais grande mais a carga contínua ainda devem entrar com folga no nominal do conjunto.
- **Nível de carga prolongado:** trabalhar perto de 100% da saída durante muito tempo aumenta o desgaste e a temperatura, enquanto um conjunto mantido abaixo de cerca de 30% de carga por longo período pode acumular carbono, arrasto de óleo e embaçamento do escape. A faixa de funcionamento estável da maioria dos conjuntos industriais situa-se na parte média-alta do seu nominal.

Se a lista de carga conectada nunca foi reconciliada após a adição de equipamentos no local, essa lista deve ser reconstruída a partir dos motores, transformadores e aquecedores reais antes de julgar o conjunto como defeituoso.

## 3. Combustível e ar que limitam a saída sob carga

Mesmo um conjunto bem dimensionado perde potência quando o combustível ou o ar não conseguem acompanhar a procura. Estas restrições mal se notam em vazio, mas tornam-se evidentes à medida que a carga sobe.

Causas comuns verificadas no local:

- **Filtro de combustível entupido:** um filtro além do seu intervalo de serviço restringe a passagem de combustível; o motor respira sem carga mas fica sem combustível quando se exige potência.
- **Ar no circuito de combustível:** o ar introduzido após uma troca de filtro ou por uma junta solta forma bolhas que interrompem o fornecimento sob carga.
- **Água no combustível:** a água no gasóleo perturba a injeção e a combustão, produzindo marcha irregular, perda de potência e fumo instável. O separador de água deve ser verificado e drenado no intervalo previsto.
- **Admissão de ar restrita:** um filtro de ar entupido bloqueia o oxigénio, o motor trabalha em mistura rica e não entrega potência plena, muitas vezes com fumo negro sob carga.
- **Injetores desgastados ou má atomização:** injetores que pulverizam de forma irregular deixam parte do combustível por queimar, limitando a saída.
- **Falha do turbocompressor:** em motores grandes, um turbo desgastado ou preso reduz a pressão de sobrealimentação e limita a potência disponível.
- **Qualidade do combustível:** combustível de baixa qualidade ou contaminado queima de forma irregular e reduz a saída, sobretudo em carga contínua.

| Ponto de verificação | O que inspecionar | Sinal típico da causa |
|---|---|---|
| Filtro e linhas de combustível | Idade do filtro, estanqueidade das juntas, ar no sistema | Marcha irregular ou perda de potência com a subida da carga aponta para restrição de combustível |
| Separador de água | Intervalo de drenagem, nível de água, estado de armazenamento | Acumulação recorrente de água aponta para combustível ou vedação do depósito |
| Filtro de ar e admissão | Estado do filtro, conduta e mangueira | Fumo negro mais potência fraca sob carga aponta para restrição de ar |
| Injetores e turbo | Atomização, carbono, pressão de sobrealimentação | Perda persistente de potência após renovar filtros aponta para desgaste de injetores ou turbo |
| Origem do combustível | Fornecedor, antiguidade do armazenamento, contaminação | Mau funcionamento em todos os regimes remonta à qualidade do combustível |

O primeiro passo seguro é reduzir a carga e registar se a velocidade e a tensão se recuperam. Trocar filtros e drenar o separador são tarefas de rotina que não exigem abrir o motor; o teste dos injetores, a inspeção do turbo e o ajuste do regulador devem ser feitos em oficina ou por um técnico de assistência no local.

## 4. Verificações de saída elétrica e excitação

Quando o motor mantém a velocidade mas a tensão cai ou o alternador entrega pouca saída, a falha está no lado elétrico e não no combustível.

Pontos que um técnico verificará:

- **Regulador de tensão (AVR):** o regulador automático controla a excitação; um AVR defeituoso ou mal calibrado deixa a tensão oscilar ou cair sob carga.
- **Circuito e enrolamento de excitação:** ligações soltas ou um enrolamento de excitação enfraquecido reduzem o campo magnético de que o alternador precisa para gerar tensão.
- **Escovas e anéis coletores:** em alternadores com escovas, escovas gastas ou anéis sujos interrompem a corrente de campo. Alternadores sem escovas que ficaram muito tempo parados também podem perder o magnetismo residual e precisar de remagnetização antes de recuperar a tensão.
- **Disjuntor de saída e terminais:** um disjuntor aberto ou meio fechado, um terminal de saída solto ou uma fase mal ligada podem cortar ou enfraquecer a entrega mesmo quando o alternador está saudável.
- **Equilíbrio de fases:** uma carga trifásica muito desequilibrada sobrecarrega uma fase e pode disparar a proteção ou baixar a tensão nessa fase.
- **Secção e comprimento do cabo:** um cabo de saída demasiado fino ou longo cria a sua própria queda de tensão entre os terminais do alternador e a carga, de modo que o conjunto parece fraco na extremidade distante embora os seus terminais marquem correto.

Este lado elétrico sobrepõe-se às verificações do guia do [conjunto que arranca mas não transfere energia](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/), onde o AVR, o disjuntor e o caminho de excitação são revistos no contexto do ATS.

## 5. Corrente de arranque dos motores e opções de arranque suave

Um motor grande é muitas vezes o gatilho que dispara um conjunto que de resto está saudável. Quando um motor arranca direto à linha, consome uma corrente de arranque elevada até o rotor atingir a velocidade, e essa corrente pode exigir mais kVA nos primeiros instantes do que a própria carga de funcionamento.

Formas de reduzir esse choque de arranque:

- **Arranque suave:** eleva a tensão do motor de forma gradual para limitar o degrau inicial de corrente.
- **Arranque estrela-triângulo:** liga os enrolamentos do motor em estrela durante o arranque e depois passa a triângulo em funcionamento, reduzindo a corrente de arranque.
- **Sequência de arranque:** arrancar primeiro os motores mais grandes ou escalonar os arranques, em vez de ligar todos ao mesmo tempo.
- **Carga do motor ao arrancar:** descarregar bombas e compressores antes do arranque reduz o binário que o motor tem de vencer durante a aceleração.

Se o conjunto dispara apenas quando um motor específico arranca, compare o kVA de arranque desse motor com a capacidade de arranque de curto prazo do conjunto antes de concluir que o alternador ou o motor está defeituoso.

## 6. Definições de proteção e instalação do local

Por vezes a máquina está saudável, mas a proteção ou a cablagem estão definidas para uma condição incorreta:

- **Definição do disjuntor:** o disparo por sobrecorrente ou sobrecarga pode estar fixado abaixo da carga contínua real, sobretudo após uma troca de quadro ou a adição de uma nova carga.
- **Transformadores de corrente e parâmetros de proteção:** rácios de TC desajustados ou limiares de proteção inadequados podem disparar numa corrente ainda dentro do nominal do conjunto.
- **Secção do cabo:** cabos demasiado finos para a distância têm uma queda resistiva e aquecem sob carga, o que se lê como potência fraca na extremidade da carga.
- **Ligações de terra e neutro:** tomadas de terra soltas ou mal executadas podem disparar a proteção de falha de terra ou criar tensões de fase instáveis.

Estes são pontos de instalação no local e não defeitos do motor, e muitas vezes são esquecidos quando uma falha do lado da carga é atribuída ao próprio gerador.

## 7. O que registar antes de chamar um técnico

Um registo claro encurta a visita de reparação e evita substituir peças que nunca foram a causa real. Anote:

- Se a falha aparece em vazio ou apenas sob carga, e qual equipamento estava a ligar nesse momento.
- Leituras do controlador: tensão, frequência/velocidade do motor, percentagem de carga, pressão do óleo, temperatura do líquido de arrefecimento e horas de funcionamento.
- Se tensão e frequência caem juntas, ou a frequência mantém-se e apenas a tensão cai.
- Lista de motores com os respetivos kW e qualquer arranque suave ou esquema estrela-triângulo conhecido.
- Origem do combustível, último serviço de filtros e óleo, e frequência de drenagem do separador de água.
- Qualquer código ou mensagem de alarme do controlador, além do indicador de disparo do disjuntor.
- Fotos do ecrã do controlador e do quadro de saída, tiradas de uma posição segura, longe de superfícies quentes e peças em movimento.

Como contexto, um conjunto que sobreaquece sob carga tem o seu próprio conjunto de causas tratado no [guia de diagnóstico de sobreaquecimento](/blog/diesel-generator-overheating-8-causes-and-how-to-fix-them/), e a manutenção de rotina que mantém saudáveis os sistemas de combustível, ar e óleo está na [lista mensal de verificação](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). O consumo de combustível e o custo de exploração por potência são explicados separadamente no guia sobre [quanto combustível consome um gerador a diesel](/blog/how-much-fuel-does-a-diesel-generator-use-running-cost-explained-for-buyers/).

## 8. Ajustar o conjunto à carga real

Quando a revisão da capacidade mostra que o conjunto existente não consegue levar tanto a carga contínua como a corrente de arranque dos motores, a solução habitual é subir de potência ou adicionar um segundo conjunto, em vez de procurar falhas numa máquina que simplesmente ultrapassou o seu limite. Os conjuntos fechados silenciosos, como o [gerador a diesel silencioso Cummins de 500 kW](/products/cummins-500kw-silent-diesel-generator/), são escolhidos com frequência para locais onde importam tanto o controlo de ruído como uma capacidade standby estável; a nossa equipa de engenharia pode ajudar a reconciliar a lista de carga conectada, o kVA de arranque dos motores e o regime de potência antes de citar um conjunto.

A nossa fábrica em Yangzhou testa sob carga cada conjunto de exportação antes do envio num banco de carga digital de 2 MW, verificando tensão, frequência, pressão do óleo, temperatura do líquido de arrefecimento e funções de proteção ao longo de toda a faixa de carga. A garantia de fábrica padrão cobre um ano ou 1000 horas de funcionamento, o que ocorrer primeiro; motor, alternador e controlador são tratados de acordo com o contrato de compra e o documento de garantia.

## Envie-nos a sua lista de carga e leituras

Se o seu gerador dispara, cai ou para quando a carga chega, envie-nos as leituras do controlador, a lista de carga de motores e equipamentos, as horas de funcionamento, o histórico de manutenção de combustível e óleo, e quaisquer códigos de alarme. A nossa equipa de engenharia pode ajudar a distinguir se o problema aponta para dimensionamento de capacidade, restrição de combustível ou ar, corrente de arranque dos motores, ou uma falha de excitação e proteção, antes de organizar o serviço no local.
