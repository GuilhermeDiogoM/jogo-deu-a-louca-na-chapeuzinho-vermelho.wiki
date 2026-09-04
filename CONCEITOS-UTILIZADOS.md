# MOVIMENTAÇÃO DO AVATAR E DA CÂMERA
 As movimentação do avatar pelo cenário poderá ser feita tanto pelas teclas de setas quanto pelas das letras "A", "S", "D" e "W" (para a esquerda, trás, direita e frente respectivamente). A movimentação da câmera utilizará o mouse e as interações.
 O botão esquerdo do mouse poderá ser utilizado para interagir com o menu principal e assim iniciar o jogo, além de poder ser usado para, em certos momentos, interagir com objetos e atacar.
# CONCEITOS DE FÍSICA
junção <br>
colisão <br>
physics material
# ILUMINAÇÂO
 Ao todo serão usados três tipos de luz: Directional Light, Point Light e Spotlight
## Directional Light
 O Directional Light será usado para iluminar o menu e os créditos. a câmera do jogador vai 
ficar entre o ponto de luz e a tela, assim a iluminando por completo

<img width="1280" height="720" alt="Slide1" src="https://github.com/user-attachments/assets/65e260d2-e734-451a-9051-6b96a654125c" />

## Spptlight
 o Spotlight será usado uma vez na cena 2 como luz da lâmpada do cômodo na cena três abaixo
das lamparinas do covil, proporcionando uma iluminação eficiente e realista.

<img width="1280" height="720" alt="Slide3" src="https://github.com/user-attachments/assets/924f9258-7c5d-402c-980f-a34dd1c3884b" />

## Point Light
 Abaixo do avatar o point light servirá para destacar o coelho do cenário e não limitar a visão do jogador pelos Spotlights.

# Orientação a objetos:
  O jogo terá duas classes principais: Coelho(), o personagem controlado pelo jogador, e Chapeuzinho(), a personagem que vai lutar com o jogador na cena três. <br>
  A classe chapeuzinho terá os atributos int vida e Vector3 posicao e os métodos Vector3 andar{}, int atacar{}  e int perderVidas{}. A classe coelho herdará todos os atributos e métodos de Chapeuzinho(), além de ter os atributo int estiloJogo e bool jogavel e os métodos int trocarEstilo{}, Vector3 voltarMenu{} Vector3 irCréditos{}. <br>
  Os atributos é métodos exclusivos do Coelho tem apenas por objetivo trocar a jogabilidadepor animações em certos momentos e definir o tipo de jogabilidade que vai ser (ex: definir se as setas vão inclinar o coelho ou permitir que ele ande livremente pelo cenário).

<img width="1280" height="720" alt="Slide6" src="https://github.com/user-attachments/assets/4ee64ad3-f7cd-4ab4-b348-dca4c2be03b0" />
