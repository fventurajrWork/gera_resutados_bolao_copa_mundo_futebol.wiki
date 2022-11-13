# Welcome to the gera_resutados_bolao_copa_mundo_futebol wiki!
# Componentes Visuais
JFrame herdada pela classe principal do pacote application
JPanel Jogo, localizado em North contendo:
* JComboBox TimeA
* JComboBox TimeB

***

JPanel Resultado, localizado em Center, contendo uma JTextArea com os resultados dos diversos jogos da primeira fase.

***

JPanel Comandos, localizado em South, contendo:
* JButton GerarPlacar
* JButton ZerarResultados
* JButton EncerrarApp

***

# Entidades

Time, contendo o atributo **país**

# Repositórios

TimeRepository, com o método **getTimes** que retorna os 32 times participantes da primeira fase divididos em 8 grupos, nomeados de A até G, contendo 4 seleções cada. A lista de países vem de um arquivo texto.
