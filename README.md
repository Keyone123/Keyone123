# Kauã Marques

Sou desenvolvedor fullstack e mobile e estudo Ciência da Computação na UFPI.

## UFPI Connect

Um estudante se aproxima de um laboratório, abre o aplicativo e consulta os avisos daquele espaço. Essa é a proposta do UFPI Connect, meu TCC, que está em desenvolvimento.

O fluxo foi projetado assim:

1. Um ESP32 instalado em cada espaço emite um sinal Bluetooth.
2. O aplicativo em Flutter usa esse sinal para identificar a zona mais próxima.
3. A API em Spring Boot devolve os avisos daquela zona, cadastrados pelos responsáveis em um painel web.

Como o sinal Bluetooth oscila, o aplicativo só deverá confirmar a mudança de sala depois de várias leituras seguidas. Esse cálculo será feito no próprio celular, sem rastrear o estudante.

**Até aqui:** modelei o banco de dados e implementei a consulta da API que devolve apenas os avisos públicos e dentro do prazo de cada local, com testes de integração. O aplicativo, o painel e o firmware são as próximas etapas.

[Ver o código](https://github.com/Keyone123/ufpi-connect) · [Entender a arquitetura](https://github.com/Keyone123/ufpi-connect#arquitetura-do-sistema)

## Outros trabalhos

**[Majula](https://github.com/Keyone123/majula)**\
Aplicativo em Flutter e Firebase que reúne tarefas, hábitos, agenda e treinos, com registro de carga e repetições por série.

**[gym-manager](https://github.com/Keyone123/gym-manager)**\
API em Java, Spring Boot e PostgreSQL que guarda o histórico de treinos e calcula carga máxima, volume e recorde pessoal por exercício.

Também trabalho com React, Vue, Angular, React Native, Ruby on Rails, Python e Docker. [Ver todos os repositórios](https://github.com/Keyone123?tab=repositories).

## Contato

[LinkedIn](https://www.linkedin.com/in/kau%C3%A3-marques-a92106251/) · [E-mail](mailto:mkaua1011@gmail.com) · [Instagram](https://www.instagram.com/keyone1255/)
