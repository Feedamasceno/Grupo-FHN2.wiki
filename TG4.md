# Modelos de interação com aplicação de padrões GRASP

***

_• Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema._
_• Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos._

![TG4image](https://github.com/Feedamasceno/Grupo-FHN2/assets/114451502/44e99d89-3411-4d54-9817-2aae704024a0)


***

_• Descreva como os padrões foram aplicados e o motivo de sua utilização._

**Criador:**
* O Princípio do Criador que sugere que a ctlReserva é uma boa candidata a ter a responsabilidade de criar instâncias de Reserva. Isso ajuda a manter um baixo acoplamento, pois as dependências entre classes são minimizadas, e facilita a manutenção, pois as regras de criação estão centralizadas.

**Especialista na Informação:**
* O Princípio do Especialista na Informação sugere que a responsabilidade de realizar uma determinada ação deve ser atribuída à classe que possui a informação necessária para tomar essa ação. Nesse caso, a classe Agenda possui as informações referentes às Datas e Horários disponíveis, enquanto a classe Restaurante possui informações sobre a Lista de Restaurantes e as Mesas disponíveis. Esse princípio ajuda a evitar que as informações se espalhem por todo o sistema e ajuda a manter o encapsulamento.

**Acoplamento Baixo:**
* O princípio do Acoplamento Baixo destaca a importância de minimizar as dependências entre classes. Isso torna o sistema mais flexível, pois as mudanças em uma classe têm menos impacto em outras classes.

**Controlador:**
* O princípio do Controlador sugere que a classe ctlReserva deve ser designada para controlar e coordenar as interações do sistema, atuando como intermediários entre as classes que lidam com a interface do usuário e as classes que representam a lógica do sistema. Isso ajuda a manter a separação de preocupações e facilita a manutenção, já que a lógica de controle está centralizada em um lugar.

