**TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso**

**Integrantes: Alan, Lucas e Vinicius**

# **Software para auxilio no descarte de lixo eletrônico**
***

**1. O problema ou oportunidade percebida**
> O problema identificado foi a falta de eficiência e conscientização no descarte do lixo eletrônico, além de útil para o meio ambiente uma solução pode ser extremamente lucrativa. 

**2. A razão ou justificativa para esta demanda**
> A falta de visibilidade e soluções de outras empresas para esse problema, e a quantidade de danos causados pelo descarte incorreto.

**3. A descrição sucinta do produto de software que será produzido**
> Um aplicativo que revoluciona a forma como descartamos nossos resíduos! Ele usa sua localização para encontrar os pontos de coleta mais próximos e te ajuda a fazer o descarte correto. Além disso, oferece serviços de coleta em casa e te recompensa por cada ação sustentável.

**4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto**
> Qualquer pessoa que possua um equipamento eletrônico que necessite de descarte.

**5. Identifique os principais critérios de qualidade para o produto**
> Facilidade de uso, logística eficiente e um forte apelo à sustentabilidade.
***

**Modelo de caso de uso:**

**Casos de uso de negócio por ator: Usuário**

* Realizar login no aplicativo
* Verificar saldo de pontos
* Visualizar mapa de retirada
* Realizar descarte
> Dentro da opção de Realizar descarte

1.Escolher fazer descarte

2.Escolher tipo de lixo

3.Escolher tipo de coleta

* Verificar comprovante

**Casos de uso de forma resumida:**

* **Realizar login no aplicativo:** O usuário deve inserir seus dados (e-mail/cpf + senha) para realizar login no aplicativo;
* **Verificar saldo de pontos:** O usuário clica em visualizar saldo. O sistema exibe as últimas movimentações realizadas e o saldo atual. O cliente verifica o saldo de pontos;
* **Visualizar mapa de retirada:** O usuário seleciona a opção de visualizar mapa de retirada. O sistema, com base na localização atual do usuário, exibe o mapa e os pontos mais próximos. O cliente visualiza o mapa de retirada;
* **Escolher fazer descarte:** O usuário opta por realizar o descarte, selecionando tal opção. O sistema apresenta um informativo sobre o descarte. O usuário prossegue com a operação;
* **Escolher tipo de lixo:** O usuário deve escolher o tipo de lixo a ser descartado. O sistema apresenta os tipos de lixo possíveis e um breve resumo sobre cada um. O usuário seleciona o tipo de lixo que irá descartar;
* **Escolher tipo de coleta:** O usuário deve escolher o tipo de coleta a ser realizada. O sistema apresenta os tipos de coleta disponíveis. O usuário seleciona o tipo de coleta desejada;
* **Verificar comprovante:** O usuário deseja obter um comprovante do descarte realizado. Ele seleciona a opção corresponde no aplicativo. O sistema apresenta o comprovante. O usuário pode salvar como documento ou imagem. O usuário encerra a sessão.
* Caso de uso crítico/mais importante do sistema de forma completa:

**Caso de Uso - Escolher fazer descarte**

**Ator:** Usuário Objetivo: O usuário opta por fazer o descarte do lixo Pré-condições: O usuário deve estar logado no aplicativo

**Fluxo Principal**

1. O usuário seleciona a opção de realizar descarte no aplicativo.
2. O sistema exibe um informativo sobre o descarte, com os procedimentos a serem realizados.
3. O usuário lê o informativo e confirma que deseja prosseguir com o descarte.
4. O sistema confirma a operação e prossegue para os passos finais.

**Pós-condição:** O sistema é atualizado para que o usuário possa informar as especificações do lixo e realizar o descarte.

Fluxo Alternativo

3.1. O usuário decide não prosseguir com o descarte após leitura dos procedimentos e informativo. A operação é cancelada e o sistema retorna para a tela de início.

**Diagrama de caso de uso UML:**

![Imagem do WhatsApp de 2024-09-11 à(s) 23 27 20_c4c097d5](https://github.com/user-attachments/assets/40bcc518-906e-48f0-8ce6-825ff3531771)