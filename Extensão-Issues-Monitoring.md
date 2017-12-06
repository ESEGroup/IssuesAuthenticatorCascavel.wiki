## Extensões

O código da versão extendida do sistema pode ser encontrado no **[Repositório Issues Monitoring](https://github.com/pedrorv/IssuesMonitoring/tree/cascavel)**.

### Banco de Dados:
Foram realizadas extensões nas tabelas do banco de dados a fim de adicionar informações relevantes para o desenvolvimento do aplicativo. Atributos como ssid, latitude e longitude foram adicionados tanto no banco quanto no modelo. Analogamente, os atributos temperatura e umidade referentes às preferências do usuário do laboratório também foram inseridos.
>              Lab                          User_Lab
>              ssid CHAR(255) NOT NULL      temp_min FLOAT NOT NULL  
>              latitude FLOAT NOT NULL      temp_max FLOAT NOT NULL 
>              longitude FLOAT NOT NULL)    umid_min FLOAT NOT NULL
>                                           umid_max FLOAT NOT NULL

* **Scripts modificados:** create_db.py; laboratorio.py; usuario_lab.py;

***

### Interface Web:
Com a adição de novos atributos no banco de dados, tornou-se necessária uma forma de inserir os dados no Issues Monitoring. Para tal, evoluções na interface web foram feitas como inserir e alterar preferências ambientais para cada usuário do laboratório assim como inserir SSID e coordenadas do laboratório.

* **Scripts modificados:** editar_lab.html; labs.html; cadastro_usuario_lab.html; alterar_usuario_lab.html; web.py

***

### Serviços:
Para possibilitar a comunicação entre o servidor do Issues Monitoring e o aplicativo Issues Authenticator foram criados _web services_ utilizando a arquitetura REST. Os serviços constituem as funcionalidades principais do sistema como validar usuário, registrar entrada, registrar saída e atualizar preferências ambientais.
* **Scripts modificados:** usuario.py; usuario_sistema.py; web.py
* **Scripts criados:** authenticator.py

`@app.route('/validar_usuario_authenticator', methods=["POST"])`

`@app.route('/registrar_entrada_authenticator', methods=["POST"])`

`@app.route('/registrar_saida_authenticator', methods=["POST"])`

`@app.route('/atualizar_preferencias_authenticator', methods=["POST"])`

***
