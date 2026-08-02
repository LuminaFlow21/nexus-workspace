docker é um "container" com um sistema operacional dentro. Ele é leve e rápido. ele funciona como um programa que roda dentro do sistema operacional, mas ele é isolado do sistema operacional. assim impedindo que um programa interfira no outro. um exemplo é o postgreSQL, que dentro do container tem um sistema operacional e o postgreSQL rodando dentro dele, assim quando eu quiser usar o postgreSQL em outra máquina, eu só preciso instalar o docker e rodar o comando para subir o container. no caso do nexus eu vou rodar o docker-compose up para subir o postgresql, redis e o python.




imagem é como se fosse uma class no python, um molde

container é como se fosse um objeto no python, uma instancia daquele molde

docker é como se fosse uma linguagem que permite funcionar tudo, (ex. o python que identifica um class e cria uma instancia).

volume é como se fosse um hd externo, onde os dados persistem fora do container. pois se o container for excluido, os dados somem, tipo uma função python, quando ela acaba, as variaveis dela são apagadas da memoria, a analogia é a mesma, a função é o container e a variavel é os dados.  o volume impede que isso aconteça, os dados ficam no hd externo, e mesmo que o container seja excluido, os dados continuam la.

uma utilidade do docker, é em  Escalonamento Horizontal (Scaling) eu pego a imagem, distribuo em 10 servidores diferentes, na frente dessas 10 maquinas coloco um (Load Balancer), e os usuarios são divididos entre os servidores.

(ex. Se na Black Friday o tráfego aumentar para 5 milhões de usuários, você não precisa comprar um computador gigante. Você simplesmente diz ao servidor: "Docker, crie mais 40 instâncias em mais 40 máquinas agora".)
