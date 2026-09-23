Integrantes do grupo: 

*Rafael Dantas de Moraes - 10736655*

*João Pedro Pereira Monteiro - 10727509*

WIKI contendo itens da entrega pedidos na tarefa de Projeto de Software no Alice 3

# 1) Storyboard
### Roteiro
## 1. Roteiro (Storyboard)

### Cena 1 – A pergunta

Josep está parado diante de Andrey, em um terreno aberto com uma construção de pedra ao fundo. Andrey se dirige ao Josep para perguntar onde fica a padaria.

**Fala do Andrey:**  
"Olá, você sabe onde é a padaria?"

### Cena 2 – A resposta

Josep responde e indica o caminho a Andrey, que escuta a explicação.

**Fala do garoto:**  
"Pegue em frente na próxima direita!"

### Cena 3 – O agradecimento

Andrey agradece a informação e se prepara para ir embora.

**Fala de Andrey:**  
"Ahh OK, Obrigado moço!"

### Cena 4 – A saída girando

Andrey começa a caminhar em direção à padaria ao fundo, mas sai girando (spinning) pelo caminho. Josep permanece parado, observando a cena.

### Cena 5 – Final

Com Andrey já distante, Josep comenta a situação rindo, encerrando a animação.

**Fala de Josep:**  
"Ele sempre faz isso! Ha ha!"


## 2. Planejamento da Implementação

A animação será desenvolvida no Alice 3 utilizando dois personagens: um garoto de terno e um personagem de boné vermelho. Primeiro, o personagem de boné irá perguntar onde fica a padaria. Em seguida, o garoto irá orientá-lo sobre o caminho. Depois, o personagem de boné agradecerá, sairá girando em direção à padaria e, por fim, o garoto comentará o acontecido rindo.

Durante a implementação, o cenário foi composto por um terreno aberto e por uma construção de pedra ao fundo, que representa a padaria, por serem os elementos disponíveis na galeria do Alice 3.

Para realizar a animação, serão utilizados recursos de fala (balões de diálogo), movimentação (o personagem de boné se afastando em direção à construção ao fundo) e rotação (o giro do personagem na cena 4 e a mudança de direção dos personagens).


<img width="1500" height="1266" alt="WhatsApp Image 2026-09-07 at 18 26 06" src="https://github.com/user-attachments/assets/6717b807-7137-401a-ac30-d951930cd2e0" />

# 2) Planejamento de Implementação
<img width="876" height="484" alt="image" src="https://github.com/user-attachments/assets/2a2c24d0-c6d3-4851-ad4e-cb192098ec14" />
Planejamento da Implementação (Algoritmo)

Configuração (Setup):

 - Cenário: Rua/Vila (Ground).
 - Objetos (Instâncias): Josep e Andrey (da classe Personagem).

Sequência Lógica (myFirstMethod):

 1 - doInOrder (Orientação inicial)
 
 - Josep vira (LEFT, 0.25) — se ajustando na cena.
 - Andrey vira (RIGHT, 0.25) — fica de frente para o Josep.


 2 - doInOrder (Pergunta e Resposta)

 - Andrey diz "Olá, você sabe onde é a padaria?".
 - Josep diz "Pegue em frente na próxima direita!".


 3 -doInOrder (Agradecimento)

 - Andrey diz "Ahh OK, obrigado, moço!".
 - Josep vira (RIGHT, 0.25) — reage/observa o Andrey indo.


 4 - doInOrder (Confusão e Partida)

 - Andrey vira (RIGHT, 4.0) — gira confuso, "perdendo" o rumo.
 - Andrey move FORWARD (10.0) — segue andando mesmo assim.


 5 - doInOrder (Comentário final)

 - Josep diz "Ele sempre faz isso! Ha ha!".


# 3) Projeto Alice POO
<img width="640" height="360" alt="thumbnail" src="https://github.com/user-attachments/assets/144f5c12-c99e-4527-ba48-30f60b70f36e" />

Link para visualização do projeto: https://youtu.be/4x71tjB0qsk?si=OmLN5DrHarVIxt75

# 4) Explicação dos conceitos apreendidos de Orientação a Objetos por meio da Animação Alice
Link para visualização da explicação: https://youtu.be/HZAvCcIF5Pc?si=DQTGb9My5WMbXNQs


