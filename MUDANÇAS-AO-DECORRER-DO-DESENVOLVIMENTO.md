# Mudanças para o jogador

## Gráficos
Inicialmente, o jogo teria uma jogabilidade em 3D. Porém, devido a fatores internos, decidiu-se alterar a jogabilidade para 2D. Essa mudança se restringe à movimentação e ao design das personagens, enquanto o mapa do jogo permanece em 3D.

## Fases
Será removida a fase na qual o jogador precisa desviar dos pássaros, restando apenas a fase de luta e o tutorial. Para contextualizar o jogador sobre os acontecimentos do filme, após a luta serão utilizadas imagens das cenas seguintes, acompanhadas de textos explicativos.

# CONCEITOS

## Junção:
Inicialmente, a cena do tutorial terminaria quando o jogador passasse pelas portas duplas, que se abririam simultaneamente quando apenas uma delas fosse empurrada. A condição para o encerramento da cena será mantida; porém, haverá apenas uma porta que, por sua vez, estará unida somente ao batente.

## Physics material
O ricochete não será mais implementado, eliminando, assim, a necessidade do componente responsável por promovê-lo. Entretanto, outros tipos de Physics Materials ainda serão mantidos, como os relacionados à gravidade e à colisão.

## RayCast
O RayCast será implementado nos projéteis das personagens durante os ataques e como área de alcance do olhar do sapo. Essa mudança não se deve apenas à exclusão da cena do bonde, mas também à necessidade de implementá-lo nessas situações. Após uma discussão interna da equipe, o RayCast foi considerado a ferramenta mais apropriada para atender a essas funcionalidades.

## Classes
Além da remoção da classe que representa o bondinho, também foi decidido que, em vez de criar duas classes independentes — uma para o coelho e outra para a Chapeuzinho —, será criada uma classe geral Personagem(), que será especializada em Avatar e NPC. Essa abordagem tem como objetivo seguir as boas práticas de programação, promovendo maior reutilização e organização do código.

## tipo de iluminação
Visto que o Spot Light perdeu sua função após a conversão da jogabilidade do jogo para 2D, foi decidido que esse tipo de iluminação será totalmente descartado do projeto.