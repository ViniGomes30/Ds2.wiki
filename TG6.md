![image](https://github.com/user-attachments/assets/1def489c-4a59-444f-840b-f5d1cf5f39af)

>  Camada de Apresentação:
Composta pelos pacotes AppInterface e Mapa.
Esta camada é responsável pela interface com o usuário e pela apresentação das informações do sistema.
Representa a interface gráfica e visual do sistema, que possibilita a interação do usuário com as funcionalidades disponibilizadas pela aplicação.

> Camada de Negócio:
Inclui os pacotes MngLixo, MngClientes, MngMapa.
Esta camada contém a lógica de negócio do sistema, onde estão implementadas as regras e processos que definem o comportamento da aplicação.
Ela realiza o tratamento das operações e das regras de negócios relacionadas à gestão de lixo, clientes e mapas.

> Camada de Database:
Composta pelos pacotes DBLixo, DBClientes, DBColeta.
Responsável pelo gerenciamento e acesso aos dados do sistema.
Esta camada faz a comunicação com o banco de dados, garantindo que os dados sejam armazenados, consultados e manipulados de acordo com as necessidades do sistema.

# O Padrão de Arquitetura utilizado foi o de camadas.
Cada camada tem uma função específica, e as interações entre elas são bem definidas. A camada de Apresentação interage com a camada de Negócio para solicitar dados e funcionalidades, enquanto a camada de Negócio realiza o processamento e interage com a camada de Database para gerenciar os dados. Esse modelo promove o desacoplamento, permitindo que cada camada possa ser modificada ou substituída sem grandes impactos nas demais.
