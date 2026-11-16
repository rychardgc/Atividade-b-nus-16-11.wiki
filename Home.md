
<img width="1536" height="864" alt="image" src="https://github.com/user-attachments/assets/36488b16-02f1-4460-b1ca-e4decca22c2e" />
<img width="1536" height="864" alt="image" src="https://github.com/user-attachments/assets/ac62d8f4-8f13-4573-bb00-5afc7bc649e7" />
<img width="1536" height="864" alt="image" src="https://github.com/user-attachments/assets/3b258fbc-aacb-4902-8b8a-b80aee5b73ca" />
<img width="1536" height="864" alt="image" src="https://github.com/user-attachments/assets/0b3bbcb2-59d1-4a8a-b3ad-d293f09fc948" />
<img width="1536" height="864" alt="image" src="https://github.com/user-attachments/assets/72be9499-bda4-45eb-a670-c446708e82c4" /> 
<img width="1536" height="864" alt="image" src="https://github.com/user-attachments/assets/81ead9ed-0348-4646-b3ba-3d05a29320f0" />


1. Visão Geral do Projeto
O sistema simula uma arquitetura de Sensores IoT orientada a objetos, aplicando conceitos avançados de programação como:
 * Interface (Monitoravel)
 * Classe Abstrata (Sensor)
 * Herança / Polimorfismo (SensorTemperatura e SensorPresenca)
 * Classe de Teste / Execução (TestESensores)
2. Estrutura de Componentes
🔹 A Interface: Monitoravel
Define o contrato básico que qualquer dispositivo monitorável na rede IoT deve cumprir:
 * boolean verificarConexao();
 * void enviarAlerta(String mensagem);
🔹 A Classe Abstrata: Sensor (Implementa Monitoravel)
Atua como a base para todos os tipos de sensores, contendo atributos e métodos comuns:
 * Atributos: identificador (String), ativo (boolean), CARGA_MINIMA (constante double) e ultimaLeitura (double).
 * Construtor: Inicializa o identificador e o estado de atividade do sensor.
 * Métodos implementados da interface: verificarConexao() (retorna o estado ativo) e enviarAlerta() (exibe mensagens formatadas no console).
🔹 A Subclasse: SensorTemperatura (Estende Sensor)
 * Atributos específicos: temperaturaMaxima (double).
 * Métodos sobrescritos (@Override):
   * realizarLeitura(): Gera valores simulados de temperatura utilizando Math.random() e exibe o resultado formatado.
   * exibirdados().
🔹 A Subclasse: SensorPresenca (Estende Sensor)
 * Métodos sobrescritos (@Override):
   * realizarLeitura(): Simula a detecção de presença gerando valores aleatórios que definem o status entre "Movimento" e "Sem movimento".
🔹 A Classe de Teste: TestESensores
 * Realiza a instanciação dos objetos (como TEMP-01 e PRES-01).
 * Executa rotinas de exibição de dados iniciais, laços de repetição para simulação de leituras contínuas e testes de referência genérica utilizando a interface Monitoravel.
3. Exemplo de Execução no Terminal
Conforme visto na janela de terminal do BlueJ, o programa inicia listando os dados cadastrados dos sensores:
 * Sensor de Temperatura: ID: TEMP-01 | Status: Ativo | Última Leitura: 0,0 °C
 * Sensor de Presença: ID: PRES-01 | Status: Ativo | Última Leitura: Sem movimento
Em seguida, o sistema interage com o usuário solicitando a quantidade de rodadas de leitura desejadas para prosseguir com a simulação.
