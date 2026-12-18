---
title: "Por que a velocidade ou frequência de um gerador a diesel oscila (caça de rotação): verificações de alimentação de combustível, regulador e atuador"
date: "2026-12-18"
excerpt: "Quando o ponteiro de frequência sobe e desce e o motor oscila ou caça, o problema costuma estar no lado do controle de rotação do motor, e não no alternador. Este guia separa falhas de alimentação de combustível de falhas de regulador e atuador, lista as verificações em ordem de campo e explica como a velocidade instável afeta a carga conectada."
image: "/images/blog/generator-speed-frequency-hunting.jpg"
---

![Grupo gerador a diesel aberto da Cummins em pátio de fábrica: motor, radiador, alternador e painel de controle visíveis](/images/blog/generator-speed-frequency-hunting.jpg)

Em um gerador de reserva em bom estado, a frequência fica estável em 50 Hz (1500 rpm para um conjunto de quatro polos), e os ponteiros de tensão e corrente se movem com tranquilidade. Outro quadro aparece quando a frequência oscila para cima e para baixo, o motor dá impulsos e o conjunto começa a caçar ou ciclar: o ponteiro vai e volta, a cor da fumaça muda com o pulso, e contactores ou relés podem vibrar sob a oscilação. Este guia segue as perguntas de pós-venda e a prática de banco de carga registradas em nossa fábrica de Yangzhou. Ele foca no lado do controle de rotação do motor e separa as falhas de alimentação de combustível das falhas de regulador e atuador, em vez de tratar todo o conjunto como uma única incógnita.

## 1. Como se vê uma velocidade ou frequência instável

A instabilidade de rotação aparece primeiro no indicador de frequência do controlador e depois na carga conectada.

- **Oscilação de frequência:** o ponteiro fica acima e abaixo do ponto de ajuste repetidamente, em vez de manter 50 Hz. A rotação correspondente do motor oscila em torno de 1500 rpm. Em um conjunto de 60 Hz, a rotação de referência é 1800 rpm.
- **Caça e fumaça:** o motor pulsa, a cor do escapamento muda a cada impulso, e o conjunto não se estabiliza em uma rotação de marcha lenta ou de carga estável.
- **Sinais do lado da carga:** as luzes piscam, motores e contactores reagem à oscilação, e tensão e frequência se movem juntas quando o motor falta controle de rotação.

Ajuda separar os dois lados cedo. Uma tensão que cai ou desaba sob carga aponta para o alternador ou o AVR, revisados no [guia: liga mas não transfere potência](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/). Uma frequência que oscila enquanto a tensão está aproximadamente presente aponta para o lado do controle de rotação tratado aqui. Se o motor não gira de forma alguma, a verificação separada de falhas de partida está no [guia: não liga](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/).

## 2. Primeira verificação: a alimentação de combustível

Um suprimento irregular de combustível é um ponto de partida comum para a caça, porque o motor só pode manter uma velocidade constante quando o combustível chega aos cilindros em um ritmo uniforme.

- **Filtro de combustível ou separador de água entupidos:** um filtro restrito deixa o motor sem combustível de forma intermitente, e um separador com água acumulada faz o combustível chegar de maneira desigual. Se o separador precisa ser drenado todo dia ou se há água visível no combustível, os sintomas e passos de limpeza são tratados no [guia: água no combustível diesel](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
- **Combustível de má qualidade:** combustível fora da especificação, contaminação ou mistura de tipos causam combustão irregular e velocidade instável.
- **Ar ou água na linha de combustível:** uma bolha de ar ou umidade retida torna o suprimento intermitente, de modo que a velocidade afrouxa e aperta a cada pulso.

Verificações nesta ordem: trocar o filtro de combustível, drenar e inspecionar o separador de água, purgar o ar da linha e rastrear qualquer conector ou vedação soltos, e confirmar se o combustível em uso corresponde à especificação do motor.

## 3. Verificações do regulador e do sistema de controle de rotação

Depois de descartar o lado do combustível, o sistema de controle de rotação é o próximo local a inspecionar.

- **Haste do regulador mecânico:** em um comando mecânico, uma haste do acelerador solta, biela desgastada ou folga excessiva impede que o regulador acompanhe a carga do motor com rapidez.
- **Ajustes do regulador eletrônico:** um controlador eletrônico de velocidade ajustado incorretamente, descalibrado ou perdendo o controle pode produzir um sinal de velocidade que sobe e desce.
- **Atuador e biela de ligação:** o atuador do acelerador pode travar, e sua biela dobrar ou desgastar, de modo que a cremalheira de combustível não se mova suavemente em todo o curso.

Inspecione a haste do acelerador e a biela quanto a aperto e folga, verifique os parâmetros do regulador eletrônico com o esquema de controle fornecido com o conjunto, e confira se o atuador se move sem travamento ou degrau no curso.

## 4. Influência da carga na velocidade

A carga também influencia como o regulador precisa trabalhar.

- **Mudanças bruscas de carga:** grandes partidas de motores e choques de carga repetidos derrubam a rotação e a deixam recuperar, forçando o regulador a corrigir sem parar. Se o conjunto dispara ou perde potência só depois que a carga chega, as verificações de capacidade e partida de motor são revisadas no [guia: disparos e perda de potência](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/).
- **Funcionamento prolongado em baixa carga:** acúmulo de carbono e depósito úmido por carga leve prolongada podem tornar a combustão instável, o que aparece como funcionamento áspero e velocidade desigual. As causas e a prática de banco de carga são tratadas no [guia: subcarga e depósito úmido](/blog/why-a-diesel-generator-should-not-run-on-very-low-load-underloading-wet-stacking-and-load-bank-practice/).

## 5. Sequência recomendada de verificações em campo

Das mais frequentes e acessíveis ao comando do motor:

1. **Registrar a observação:** anotar a faixa de oscilação de frequência e rotação, se a falha aparece sob carga ou em marcha lenta, e qualquer código de alarme do controlador exibido.
2. **Alimentação de combustível:** trocar o filtro, drenar o separador, purgar a linha e verificar a qualidade do combustível.
3. **Haste mecânica:** apertar e revisar a haste do acelerador e a haste do regulador quanto a desgaste e folga.
4. **Regulador e atuador:** verificar os parâmetros do regulador eletrônico e inspecionar o atuador quanto a travamento, biela dobrada ou curso desigual.
5. **Carga e regime:** revisar o perfil de carga e se o conjunto está rodando leve demais por muito tempo.

## 6. Verificação do lado de fábrica

Nossa fábrica de Yangzhou testa cada conjunto de exportação sob carga em um banco de carga digital de 2 MW, verificando tensão, frequência, pressão de óleo, temperatura do refrigerante e funções de proteção em toda a faixa de carga antes do embarque. Os parâmetros do regulador são ajustados ao esquema de controle acordado durante o teste de fábrica. Em campo, o engenheiro de comissionamento deve verificar a frequência em regime estável e a recuperação após um degrau de carga onde as condições permitirem, em vez de julgar o conjunto só pela marcha lenta. As verificações rotineiras do motor para cada visita mensal estão listadas na nossa [lista de manutenção](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/).

## Envie-nos suas observações de velocidade e frequência

Se a frequência do seu gerador oscila para cima e para baixo, o motor dá impulsos ou caça, ou o controlador aciona um alarme de velocidade ou frequência, envie-nos a leitura do horímetro, o modelo do controlador e a mensagem exibida, a faixa de oscilação de frequência e rotação, o estado do filtro de combustível e do separador, e se a falha aparece apenas sob carga. Nossa equipe de engenharia pode ajudar a avaliar se o problema está na alimentação de combustível, no regulador ou no atuador, e confirmar os ajustes corretos e as peças de reposição para a sua instalação.

[Solicitar orçamento](/contact)
