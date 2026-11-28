---
title: "Gerador a diesel arranca, mas não transfere energia: verificações no ATS, disjuntor e AVR"
date: "2026-11-28"
excerpt: "Quando o motor funciona, mas o prédio permanece sem energia, a causa costuma estar no disjuntor de saída, na lógica do ATS, no sistema de excitação/AVR ou na fiação da carga. Este guia explica onde medir primeiro e o que enviar ao técnico."
image: "/images/blog/blog-cummins-200kw-standard.jpg"
---

![Grupo gerador a diesel aberto preparado para inspeção elétrica](/images/blog/blog-cummins-200kw-standard.jpg)

Um gerador que arranca, mas não assume a carga, é uma falha diferente de um grupo que não liga de forma alguma. O motor já provou que consegue girar, acender e funcionar, mas a iluminação, os motores ou os equipamentos de processo continuam na rede, ou permanecem sem energia depois que o ATS deveria ter transferido o quadro. Nesta etapa, verificar apenas bateria ou combustível não resolverá o problema.

Este guia segue a sequência usada pela nossa equipe de serviço em campo: primeiro confirmar se o alternador produz tensão, depois verificar o disjuntor de saída e a proteção, em seguida o comutador de transferência automática e, por fim, a fiação e o equilíbrio da carga. As medições elétricas devem ser feitas por um eletricista qualificado, com bloqueio e sinalização, pontas de prova adequadas e o diagrama unifilar do local.

## 1. Separar “o motor funciona” de “a energia chega à carga”

Um sistema de emergência pode falhar de forma independente em quatro etapas:

1. O controlador recebe o sinal de perda de rede e dá partida no motor.
2. O alternador forma tensão após o motor atingir a rotação nominal.
3. O disjuntor de saída fecha e o sistema de proteção libera a alimentação da carga.
4. O ATS transfere o barramento do prédio da rede para o gerador.

Se o motor funciona, mas o barramento do prédio não muda, a falha pode estar em qualquer etapa após a partida. Não considere o gerador defeituoso antes de medir a tensão nos terminais do alternador, no disjuntor lado gerador, na entrada do ATS e nos terminais da carga.

É útil anotar o que o controlador mostra: alarme, retardo de transferência, disjuntor aberto, subtensão, sobrecorrente ou falta de fase. Essas mensagens reduzem a busca antes de abrir qualquer quadro.

## 2. Verificar a saída do alternador: tensão, frequência e rotação

Antes de revisar o ATS, confirme se o gerador está produzindo eletricidade.

Em um grupo de 50 Hz, a rotação nominal costuma ser 1500 rpm; em um de 60 Hz, 1800 rpm. Meça a frequência no controlador ou nos terminais do alternador. Se a frequência estiver baixa ou instável, o motor pode não atingir a rotação nominal por restrição de combustível, problema no regulador, ar no sistema de combustível ou sobrecarga. Se a frequência estiver estável, mas a tensão faltar ou oscilar, a falha tende a estar na excitação, no AVR, nas escovas, no enrolamento de campo ou no magnetismo residual.

Em um alternador sem escovas que ficou parado por muito tempo, o magnetismo residual pode se perder. O motor funciona normalmente, mas o alternador não consegue criar a tensão inicial necessária para a excitação. Isso é diagnosticado quando rotação e combustível estão normais e a tensão de saída permanece próxima de zero.

| Ponto de verificação | O que medir | Causa típica de falta de energia |
|---|---|---|
| Tela do controlador | Frequência, tensão, código de alarme | Rotação normal, tensão zero: excitação ou AVR |
| Terminais do alternador | Tensão entre fases e fase-neutro | Sem tensão aqui significa falha antes do disjuntor |
| Rotação do motor | 1500 rpm em 50 Hz ou 1800 rpm em 60 Hz | Rotação baixa ou instável aponta para combustível/regulador |
| Bateria e alimentação de controle | Tensão de 12 V ou 24 V | Alimentação de controle fraca pode impedir o fechamento do disjuntor ou a transferência do ATS |

## 3. Inspecionar o disjuntor de saída e o bloqueio de proteção

Se o alternador produz a tensão correta, mas a carga continua sem energia, o próximo ponto é o disjuntor lado gerador.

Verifique se o disjuntor disparou para a posição aberta. Uma sobrecorrente, curto-circuito, falha à terra ou bloqueio de proteção pode deixar o motor funcionando, mas impedir que o disjuntor alimente o barramento. Registre a indicação de disparo antes de religar qualquer coisa. Religar sem encontrar a causa pode repetir o disparo durante uma queda de energia.

Também verifique:

- Terminais do disjuntor soltos, queimados ou descoloridos.
- Alimentação do circuito de fechamento do disjuntor.
- Ajustes de proteção de subtensão, sobrecorrente e falha à terra.
- Seção e terminações do cabo de saída quanto a queda de tensão excessiva.
- Equilíbrio das três fases após a carga ser restaurada.

A partida de um motor gera uma corrente de partida elevada. Se o disjuntor dispara apenas quando os motores ligam, revise o método de partida, a seção do cabo, o ajuste do controlador e se a capacidade do gerador cobre o kVA de partida do motor.

## 4. Testar a lógica de transferência do ATS e a detecção de rede

O ATS decide quando desconectar a rede, fechar o contator do gerador e devolver o barramento depois que a rede estabilizar. Um gerador pode funcionar perfeitamente e o ATS não transferir por um problema de detecção, alimentação de controle ou contator.

Verifique nesta ordem:

1. **Modo automático:** confirme se o controlador e o ATS estão em modo automático, não manual ou teste.
2. **Detecção de rede:** verifique se o circuito de medição da rede detecta uma perda real de alimentação. Um cabo de amostra rompido, fase ausente ou sinal de transformador incorreto pode fazer o ATS acreditar que a rede ainda está saudável.
3. **Alimentação de controle:** o circuito auxiliar do ATS precisa de alimentação estável. Bateria fraca, fusível solto ou alimentação de controle morta pode impedir o fechamento do contator.
4. **Bobina do contator ou disjuntor:** ouça se o contator de transferência energiza. Se a bobina não aciona, pode precisar de substituição; se aciona, mas o barramento não muda, procure contatos, intertravamento ou ligação mecânica.
5. **Retardo de transferência e retorno:** alguns controladores aguardam aquecimento do motor, estabilidade da rede e um retardo fixo antes de transferir ou retornar. Confirme se os ajustes correspondem ao projeto do local.
6. **Intertravamento mecânico:** os contatores de rede e gerador não devem fechar juntos. Um intertravamento danificado ou mal ajustado pode bloquear a transferência do gerador por segurança.

Se a rede retornar, mas o gerador não parar, verifique separadamente o circuito de detecção do ATS e o parâmetro de retardo de retorno do controlador.

## 5. Rastrear o lado da carga após o ATS

Quando o ATS mostra transferência, mas o equipamento não funciona, siga para o barramento de carga.

Verifique se o disjuntor lado carga está fechado, se os terminais estão apertados e se alguma fase foi perdida. Desequilíbrio trifásico severo, conexão de neutro solta ou disparo de fuga à terra pode deixar alguns dispositivos energizados e outros parados. Para tomadas monofásicas, confirme fase e neutro; para motores trifásicos, confirme sequência de fases e ajustes de proteção do motor.

Se houver tensão na saída do ATS, mas não em um quadro de distribuição, o ponto aberto costuma estar em cabo, bloco de terminais, disjuntor ou conexão entre esses pontos. Meça a tensão em cada etapa acessível, em vez de presumir que o cabo está bom.

## 6. Distinguir falhas de tensão de falhas do motor

O padrão ajuda a identificar o lado do sistema:

- **Frequência e tensão oscilam juntas:** revise combustível, filtro, restrição de ar, regulador, atuador e variações de carga.
- **Frequência estável, tensão oscila ou cai sob carga:** revise AVR, enrolamento de campo, escovas em alternadores com escovas, conexões de excitação soltas e equilíbrio trifásico.
- **Tensão normal no alternador, ausente no ATS:** foque em disjuntor, bloqueio de proteção, fiação de controle e contatos do ATS.
- **ATS transferido, mas quadro de carga sem energia:** revise disjuntores a jusante, terminais, continuidade de fase e proteção neutro/terra.

## 7. Preparar antes de chamar um técnico

Um pacote de diagnóstico claro reduz o tempo de reparo. Reúna:

- Código de alarme e histórico do controlador.
- Tensão nos terminais do alternador, entrada e saída do ATS e quadro afetado.
- Frequência, rotação do motor e horas de funcionamento.
- Tensão da bateria ou alimentação de controle.
- Diagrama unifilar, modelo do ATS e ajustes do disjuntor.
- Fotos da tela do controlador, armário do ATS e terminações dos cabos.
- Se a falha ocorre na primeira partida, após longo período parado ou apenas ao ligar motores.

Nossa fábrica em Yangzhou testa cada grupo de exportação sob carga em um banco de carga digital de 2 MW antes do envio, verificando tensão, frequência, pressão do óleo, temperatura do líquido de arrefecimento e funções de proteção em toda a faixa de carga. A garantia padrão de fábrica cobre um ano ou 1000 horas de operação, o que ocorrer primeiro; as condições do motor, alternador e controlador constam do contrato de compra e do documento de garantia. No local, a fiação, os ajustes do ATS, a seção dos cabos e o equilíbrio da carga ainda devem corresponder ao projeto.

## Verificações relacionadas e próximo passo

Se o gerador não arranca de forma alguma, reveja as causas comuns no nosso [guia de diagnóstico de gerador a diesel](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/). Para prevenção rotineira, siga a [lista mensal de manutenção do gerador](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). Grupos abertos como o [gerador a diesel aberto Cummins de 200–290 kW](/products/cummins-200-290kw-open-diesel-generator/) são usados com frequência quando o espaço do projeto fornece seu próprio capô, ventilação e quadro ATS.

Envie sua lista de cargas, diagrama unifilar, código de alarme do controlador e as leituras de tensão medidas. Nossa equipe de engenharia pode ajudar a identificar se o problema é falha de excitação do alternador, problema de transferência do ATS, disparo de proteção ou defeito na fiação da carga antes de organizar o serviço em campo.
