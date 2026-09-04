# MOVIMENTAÇÃO DO AVATAR E DA CÂMERA
 As movimentação do avatar pelo cenário poderá ser feita tanto pelas teclas de setas quanto pelas das letras "A", "S", "D" e "W" (para a esquerda, trás, direita e frente respectivamente). A movimentação da câmera utilizará o mouse e as interações.
 O botão esquerdo do mouse poderá ser utilizado para interagir com o menu principal e assim iniciar o jogo, além de poder ser usado para, em certos momentos, interagir com objetos e atacar.

# CONCEITOS DE FÍSICA
junção <br>
colisão <br>
physics material

# RayCast
  Durante a fase no bondinho na terceira cena, o Raycast será incorporado na classe Bondinho, que existe apenas para essa finalidade,
assim detectando a distancia entre o avatar, que ira aumentar caso ele caia, ou diminuir, caso o jogador consiga se aproximar 
entre o avatar e o bonde. Assim, se o coelho cair ele se afastara o suficiente para atingir a 
condição de derrota, enquanto caso se aproxime o suficiente, Boingo deslizara até o camburão e 
o jogo será terminado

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
  O jogo terá três classes principais: Bonde(), Coelho(), o personagem controlado pelo jogador, e Chapeuzinho(), a personagem que vai lutar com o jogador na cena três. <br>
  A classe chapeuzinho terá os atributos int vida e Vector3 posicao e os métodos Vector3 andar(), int atacar()  e int perderVidas(). A classe coelho herdará todos os atributos e métodos de Chapeuzinho(), além de ter os atributo int estiloJogo e bool jogavel e os métodos int trocarEstilo(), Vector3 voltarMenu() Vector3 irCreditos(). <br>
  Os atributos e métodos exclusivos do Coelho tem apenas por objetivo alternar entre os diferentes tipos de cenários, animações e transições de cenas. 
