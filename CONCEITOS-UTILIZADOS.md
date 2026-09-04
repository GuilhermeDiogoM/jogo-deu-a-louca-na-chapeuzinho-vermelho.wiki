# MOVIMENTAÇÃO DO AVATAR E da CÂMERA
 As movimentação do avatar pelo cenário poderá ser feita tanto pelas teclas de setas quanto
pelas das letras "A", "S", "D" e "W" (esquerda, atras, direita e frente respectivamente),
assim tornando o jogo acessível para destros e canhotos. a movimentação da câmera será pelo
mouse e as interações.
 Para o jogo iniciar ou o coelho atacar na cena três o botão esquerdo do mouse terá de ser
pressionado, assim como para pegar a cesta ou a prancheta no tutorial.
# CONCEITOS DE FÍSICA
junção
colisão
physycs material
# ILUMINAÇÂO
 Ao todos serão usados três tipos de luz: Directional Light, Point Light e Spotlight
## Directional Light
 O Directional Light será usado para iluminar o menu e os créditos. a câmera do jogador vai 
ficar entre o ponto de luz e a tela, assim a iluminando por completo

<img width="1280" height="720" alt="Slide1" src="https://github.com/user-attachments/assets/65e260d2-e734-451a-9051-6b96a654125c" />

## Spótlight
 o Spot ligth sera usado uma vez na cena 2 como luz da lâmpada do cômodo na cena três abaixo
das lamparinas do covil, proporcionando uma iluminação eficiente e realista.

<img width="1280" height="720" alt="Slide3" src="https://github.com/user-attachments/assets/924f9258-7c5d-402c-980f-a34dd1c3884b" />

## Point Light
 Abaixo do avatar o point light servira para destacar o coelho do cenário e não limitar a 
visão do jogador pelos Spotlights

# Orientação a objetos:
  O jogo terá duas classes principais: Coelho(), o personagem controlado pelo jogador, e
Chapeuzinho(), a personagem que vai lutar com o jogador na cena três
  A classe chapeuzinho terá os atributos int vida e Vector3 posicao e os métodos Vector3
andar{}, int atacar{}  e int perderVidas{}. A classe coelho herdara todos os atributos e
métodos de Chapeuzinho(), além de ter os atributo int estiloJogo e bool jogavel e os
métodos int trocarEstilo{}, Vector3 voltarMenu{} Vector3 irCréditos{}.
  Os atributos é métodos exclusivos do Coelho tem apenas por objetivo trocar a jogabilidade
por animações em certos momentos e definir o tipo de jogabilidade que vai ser (ex: definir
se as setas vão inclinar o coelho ou permitir que ele ande livremente pelo cenário).

<img width="1280" height="720" alt="Slide6" src="https://github.com/user-attachments/assets/4ee64ad3-f7cd-4ab4-b348-dca4c2be03b0" />
