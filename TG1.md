**Cenário de negócio / Concepção:**


_1. O problema ou oportunidade percebida;_

A franquia de restaurantes "Hora do Rango" identificou a necessidade de melhorar a organização das reservas. A gestão das muitas reservas feitas por telefone estava se tornando problemática, resultando frequentemente em reservas duplicadas para a mesma data, horário ou mesa, gerando desconforto para os clientes.

***
_2. A razão ou justificativa para esta demanda;_

A necessidade surgiu devido à desorganização das reservas nos restaurantes da franquia e à alta demanda que estava sobrecarregando os funcionários com as reservas por telefone. Além disso, a frequente ocorrência da duplicação de reservas estava causando confusão.

***
_3. A descrição sucinta do produto de software que será produzido;_

O produto é um aplicativo que permite aos clientes reservar mesas nos restaurantes da franquia de forma conveniente. Após fazer login com suas informações, os clientes preenchem um formulário indicando a unidade, horário desejado, considerando os horários disponíveis, e número de pessoas. Em seguida, escolhem uma mesa disponível com base no mapa do restaurante. O sistema solicita confirmação dos detalhes antes de finalizar a reserva. Os clientes têm a opção de editar ou cancelar a reserva, proporcionando flexibilidade.

***
_4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto;_

O usuário do produto é o cliente e o outro envolvido é o Administrador do sistema que gerencia os usuários cadastrados, gerenciar as tabelas que informam as reservas feitas e suas informações, podendo também auxiliar com problemas técnicos ou de segurança  nesse sistema. 

***
_5. Identifique os principais critérios de qualidade para o produto._

Os principais critérios de qualidade para o produto incluem: a precisão no cadastro de usuários e a validação de dados, o sistema também deve garantir a atualização de reservas para prevenir conflitos. Além disso, os administradores devem ter acesso simultâneo. Esses critérios visam assegurar a integridade dos dados, a confiabilidade das reservas e a eficiência na administração do sistema.

***
**Modelo de caso de uso:**


_1. Identificar casos de uso de negócio por ator(cumprir metas do usuário);_
* Fronteira: Aplicativo Hora do Rango de uma franquia de restaurantes.
* Atores Principais: Cliente e Administrador do Sistema.

![ObjAtores_TG1](https://github.com/Feedamasceno/Grupo-FHN2/assets/114451502/9ef8bfaf-5d25-4009-8780-f0ceffe3f85c)

***
_2. Descrever os casos de uso de forma resumida;_
* Cadastro: um cliente inicia o aplicativo e entra com os dados de cadastro, que são validados e, em seguida, registrados pelo sistema.
* Login: o cliente entra com os dados de login para ter acesso ao seu perfil.
* Preencher formulário: o cliente seleciona o restaurante desejado e preenche um formulário com as informações referentes a reserva.
* Buscar mesa: de acordo com a filtragem dos dados o sistema do restaurante disponibiliza as mesas disponíveis para reserva.
* Redefinir informações: o cliente redefine os dados da reserva de acordo com a necessidade.
* Finalizar reserva: o sistema apresenta os detalhes da reserva e após confirmação do cliente, o sistema exibe um código de protocolo e uma confirmação de que a reserva foi efetuada. O sistema atualiza as datas, horários e mesas disponíveis.
* Cancelar reserva: o cliente entra com o código de protocolo recebido após a confirmação da reserva e seleciona a opção de cancelar reserva e confirmar. O sistema exibe uma confirmação de que a reserva foi cancelada. O sistema atualiza as datas, horários e mesas disponíveis.

***
_3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;_


[Especificação do Caso de Uso - Finalizar Reserva](https://docs.google.com/spreadsheets/d/1qJeT5_OyYrLP3Ui1gvXZWu01TLT57R76-WlocH6sKa0/edit?usp=sharing)

***
_4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1._


![DiagCasoDeUso_TG1](https://github.com/Feedamasceno/Grupo-FHN2/assets/114451502/b49d6a68-72c3-4b51-94ba-4e533f31e343)
