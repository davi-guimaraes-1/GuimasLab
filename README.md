# GuimasLab

Simulador da temporada **BIOBUZZ** da FIRST Tech Challenge (FTC) que reproduz a arena, os robôs, os elementos de jogo, as regras e a pontuação, e que **executa o código de uma equipe FTC sobre um hardware virtual**, sem depender do robô físico.

> Projeto independente, em desenvolvimento. Não é afiliado à FIRST, à goBILDA, à REV Robotics, ao Pedro Pathing nem ao FTC Dashboard. FIRST, FTC e BIOBUZZ são marcas de seus respectivos titulares.

![Partida com quatro robôs](docs/img/02-partida-4-robos-ia.png)

## Por que existe

Testar código de FTC normalmente exige o robô pronto e o campo montado. O GuimasLab permite rodar o `OpMode` real da equipe, sem alterações nos arquivos, contra uma arena virtual com a pontuação do manual. Assim é possível treinar o TeleOp, conferir regras e estratégias e achar problemas no código antes de ir ao robô.

O projeto nasceu para a equipe do autor (Atlas) e o robô **AGGRON**, mas a camada de física, regras e interface não depende desse robô.

## Estado do projeto

| Área | Estado |
|---|---|
| Arena, elementos de jogo, fases e pontuação | Implementado (posições e alguns parâmetros ainda estimados) |
| Física de bolas, robôs e colisões | Implementado (modelo simplificado) |
| Hardware virtual (motores, servos, Pinpoint, telemetria) | Parcial: só os dispositivos usados pelo código da equipe |
| Execução do código da equipe | Parcial: o TeleOp roda e é coberto por testes; o Pedro Pathing real ainda não roda |
| Robôs controlados por IA | Implementado (regras simples, sem aprendizado de máquina) |
| Interface gráfica e controles | Implementado; leitura de controle físico não testada com hardware |
| Câmera, AprilTags, faltas automáticas, Pedro Pathing real | Ainda não implementado |

Detalhes em [Limitações e estado atual](#limitações-e-estado-atual).

## Funcionalidades

### Arena e regras (manual TU10)
- Campo de 144 x 144 pol., com o mesmo sistema de coordenadas do Pedro Pathing (origem no canto inferior esquerdo, heading anti-horário). Alianças: vermelha à esquerda, azul à direita.
- 40 Pollen e 16 Nectar posicionados como no manual (FLOWERS, GARDENS, pré-carga dos robôs, CELLs e áreas das alianças).
- Duas HIVES biestáveis (duas CELLs cada) que viram quando recebem 8 Pollen, ou 5 Nectar, ou 3 Nectar + 3 Pollen lançados, contando os 3 Nectar iniciais.
- Quatro FLOWERS com pilha de elementos, dono da FLOWER (Nectar mais alto) e bônus do Nectar mais baixo. GARDENS e LOADING ZONES.
- Fases: AUTO (30 s), transição (8 s) e TELEOP (2 min). Os robôs ficam desabilitados na transição e depois do fim.
- Entrada de Nectar pelo humano da aliança: um por tip e todos no último minuto.
- Pontuação: LEAVE, PARK (AUTO e TELEOP), HIVE TIP, elementos na CELL, FLOWER, bônus e GARDEN, além de Ranking Points (Swarm, Pollinator 1 e 2, vitória e empate).
- Faltas: existe uma API para creditar faltas (`Match.foul`). A detecção automática se limita a avisos no log (G407, G408 e G410).
- Validação das posições iniciais pela regra G304 (dentro do campo, no próprio lado, encostado na parede, fora da LOADING ZONE e sem tocar a FLOWER).

### Física, colisões e elementos
- Passo fixo de 5 ms, unidades em polegadas e segundos.
- Bolas com gravidade, quique, atrito de rolamento e colisão com paredes e entre si.
- Captura de elementos nas CELLs (plano de abertura) e nas FLOWERS (abertura superior).
- Robôs empurram Pollen e Nectar e sofrem a reação do impacto. Uma bola prensada contra a parede empurra o robô de volta.
- Colisão robô x robô e robô x parede (teste de eixos separadores em retângulos orientados).
- Geometria de colisão da HIVE separada do desenho: só as barras de base bloqueiam um robô baixo, que pode passar por baixo das partes elevadas.
- Lançamento balístico com spin-up do shooter.

### Robô e controle de movimentação (AGGRON)
- Dimensões reais: 425 x 446 x 280 mm.
- Base mecanum com limite de aceleração linear e angular.
- Intake frontal com capacidade de 4 elementos. Coleta apenas Pollen; o Nectar é um objeto sólido que pode ser empurrado.
- Torreta e shooter, com transferência do Pollen ao shooter.
- Anexo coletor de Pollen acionado por dois servos: estendido sob a FLOWER, derruba o Pollen de forma passiva. Os ângulos dos servos são suposições (ver limitações).

### Hardware virtual
- `HardwareMap` com os mesmos nomes de dispositivo do robô real.
- Motores (`DcMotorEx`), servos e telemetria implementados com proxies dinâmicos do Java.
- Pinpoint simulado: origem na pose do `resetPosAndIMU`, X para a frente, Y para a esquerda, heading anti-horário.
- Dashboard e `TelemetryPacket` mínimos: os pacotes são aceitos e guardados, mas ainda não são exibidos na interface.

### Execução do código da equipe
- Compila as fontes `.java` do `TeamCode` da equipe, sem alterá-las, e executa o `OpMode` escolhido (`LinearOpMode` ou `OpMode` iterativo) em tempo real. Detalhes na [seção própria](#execução-do-código-da-equipe-1).

### Partidas e modos
- **Round**: partida completa com cronômetro, fases e pontuação.
- **Teste de código**: ambiente livre, sem cronômetro nem fim de partida.
- Um robô (somente o AGGRON) ou quatro (AGGRON, um parceiro e dois adversários controlados por IA).
- Aliança e posição/orientação inicial do AGGRON escolhidas visualmente.

### Robôs controlados por IA
- Máquina de estados baseada em regras (não usa aprendizado de máquina): coletar Pollen solto, ir até a frente da CELL de cima da própria HIVE, calcular a velocidade do shooter e atirar, e estacionar na LOADING ZONE no fim.
- Contorna a estrutura da HIVE, detecta quando fica preso e, nos adversários, um dos robôs faz o papel do humano da aliança e coloca Nectar em jogo.

### Interface gráfica e controles
- Tela inicial em Swing (modo, número de robôs, aliança, posição inicial por clique e arraste, compilação do `TeamCode`, escolha do `OpMode` e da disposição das rodas).
- Arena em Java2D, com painel de placar, contagem de cada HIVE, telemetria do `OpMode` e opção de exibir a geometria de colisão.
- Controle por teclado e, opcionalmente, por controle físico (GLFW).

![Seleção da posição inicial](docs/img/01-selecao-posicao-inicial.png)
![Anexo coletor sob a FLOWER](docs/img/03-anexo-coletor.png)

*As imagens foram geradas pelo próprio simulador, em modo sem janela (renderização em imagem).*

## Execução do código da equipe

O objetivo é rodar o `TeamCode` original, sem modificar nenhum arquivo, contra o hardware virtual.

![OpMode executando no simulador](docs/img/04-opmode-no-simulador.png)

*Captura com o `DemoTeleOp`, um OpMode de exemplo incluído no repositório. O código das equipes não faz parte deste repositório.*

### Como funciona

1. A pasta `TeamCode/src/main/java` é compilada em tempo de execução (`javax.tools`) contra o classpath do simulador, em nível de linguagem 11. O resultado vai para uma pasta temporária.
2. Os `OpMode` concretos são listados e instanciados por um `URLClassLoader` próprio a cada execução (o estado estático de cada execução fica isolado).
3. O `OpModeRunner` executa o `OpMode` numa thread própria, em tempo real. O `waitForStart()` aguarda o START (tecla ENTER ou botão START do controle).
4. A cada ~15 ms o simulador executa um ciclo:
   - comandos do código (potências, velocidade do shooter, torre, servos) viram comandos do robô virtual;
   - a física avança três passos de 5 ms;
   - as leituras (Pinpoint, encoders, telemetria) voltam ao código.

```
OpMode da equipe (fontes originais)
        |  usa a API do FTC SDK
        v
Stubs (assinaturas) + classes "sombra" do simulador
        |  HardwareMap / DcMotorEx / Servo / Pinpoint / Telemetry virtuais
        v
SimHardware (comandos <-> robô)  <->  Match / Robot (física e regras)  <->  Viewer
```

### Stubs, classes sombra e bibliotecas reais

O projeto não inclui o FTC SDK nem as bibliotecas reais. Em vez disso:

- **Stubs (`libs/ftc-stubs.jar`)**: contêm somente as **assinaturas** da API (FTC SDK 12.0, Pedro Pathing 2.1.2 e FTC Dashboard 0.6.0), extraídas por `tools/dexapi.py` dos arquivos `.dex` do build Android de um projeto de equipe. Servem para o `TeamCode` compilar sem alterações. Os métodos dos stubs lançam `UnsupportedOperationException`.
- **Classes sombra**: implementações do simulador, com o mesmo nome e pacote das originais, que têm prioridade no classpath: `OpMode`, `LinearOpMode`, `HardwareMap`, `Pose2D`, `FtcDashboard` e `TelemetryPacket` (escritas à mão), e `GoBildaPinpointDriver` e `MultipleTelemetry` (geradas a partir dos stubs por `tools/shadowgen.py`, com os métodos usados delegados ao simulador; os demais avisam uma vez e devolvem o valor padrão).
- **Dispositivos por proxy**: `DcMotorEx`, `Servo` e `Telemetry` são criados com `java.lang.reflect.Proxy`, sem implementar a interface inteira.
- **Bibliotecas reais (`libs/real/`, opcional)**: JARs reais colocados nessa pasta entram no classpath antes dos stubs (configuração em `build.gradle`).

### Hardware e mapeamento assumidos

Os nomes de dispositivo e parâmetros vêm do projeto da equipe Atlas (`SimHardware` e `SdkParams`).

| Dispositivo | Nome | Efeito no robô virtual |
|---|---|---|
| Rodas | `superiorEsquerdo`, `superiorDireito`, `inferiorEsquerdo`, `inferiorDireito` | movimento mecanum (potência positiva = roda para a frente) |
| Shooter | `shooter` | `setVelocity` (ticks/s) vira velocidade de saída da bola |
| Intake | `intake` | potência acima de 5% liga a coleta |
| Transfer | `transfer` | potência positiva empurra o Pollen ao shooter (com o shooter pronto) |
| Torre | `torre` | potência vira giro; encoder de 720 ticks por volta |
| Servos | `servo`, `servo2` | posições 0 a 1 movem o anexo coletor |
| Odometria | `pinpoint` | pose relativa à origem do último reset |

O `servo1` existe no mapa, mas não tem efeito.

### Disposição das rodas

O TeleOp da equipe dá o giro com +T em `superiorEsquerdo` e `superiorDireito` e -T nos dois `inferior*`, e usa REVERSE nos `superior*` e FORWARD nos `inferior*`. As duas coisas só fazem sentido se os motores `superior*` estiverem no **lado esquerdo** do robô. Por isso o padrão é `ATLAS_SIDES` (`superiorEsquerdo` = traseira esquerda, `superiorDireito` = frente esquerda, `inferiorEsquerdo` = traseira direita, `inferiorDireito` = frente direita). É uma inferência a partir do código, escolhida por ser a única que faz o giro, o dpad e o field centric do TeleOp funcionarem; precisa ser confirmada no robô real. Com a disposição padrão (superior = frente) o robô não gira com aquela mistura. A opção é escolhida no menu.

### Estado dos OpModes testados

Levantamento feito com o projeto da equipe Atlas (11 arquivos ativos, 9 `OpMode`):

| OpMode | Resultado |
|---|---|
| `TeleOpAzul` | Executa. Coberto por testes (movimento, giro com Q/E, dpad, field centric, telemetria) |
| `TesteMontefusco`, `TesteMotor`, `TesteMotor123`, `TesteTorre`, `TestesServos`, `disgrama` | Iniciam e rodam por alguns segundos sem exceção. O comportamento não foi validado |
| `CalibragemReta` | Falha: usa o Pedro Pathing, que só existe como stub |
| `TauraMove` | Falha na construção: acessa o `hardwareMap` em inicializador de campo, que ainda é nulo nesse momento |

### Pedro Pathing

O Pedro Pathing real **ainda não roda** no simulador. Os stubs só têm assinaturas e lançam `UnsupportedOperationException`; ao executar um `OpMode` que o use, a tela mostra que o Pedro real não está no classpath.

Para rodá-lo seria necessário colocar em `libs/real/` os JARs reais da versão 2.1.2 e o `classes.jar` dos AARs do SDK 12. Isso nunca foi testado: pode haver métodos do SDK que as classes sombra ainda não implementam, e eles precisariam ser adicionados.

Observação: o Pedro 3.x tem API diferente da 2.1.2 (por exemplo, `Pose` fica em outro pacote e não há `FollowerBuilder`), então não é substituto direto.

## Tecnologias e arquitetura

| Tecnologia | Uso |
|---|---|
| Java (17 no `build.gradle`; o código compila em nível de linguagem 11) | Simulador, física, regras, IA e interface. É necessário um **JDK**, não só um JRE, porque o simulador compila o `TeamCode` em tempo de execução |
| Gradle (plugin `application`) | Build e tarefas `run`, `selfTest` e `sdkTest` |
| Swing e Java2D | Tela inicial e arena |
| `javax.tools`, `URLClassLoader` e `java.lang.reflect.Proxy` | Compilar e carregar o `TeamCode` e criar dispositivos virtuais |
| Python 3 (somente biblioteca padrão) | Ferramentas em `tools/`: leitor de `.dex` e geração de stubs e classes sombra |
| LWJGL 3.3.4 (GLFW) | **Opcional**: leitura de controles físicos, acessada por reflexão |

Não há outras dependências, e os testes não usam JUnit.

### Organização do código

```
src/main/java/
  biobuzz/                  núcleo: partida, regras, física, robô, IA, menu e visualização
    sdk/                    ponte com o código da equipe: hardware virtual, execução de OpModes, controles
      demo/DemoTeleOp.java  OpMode de exemplo
  com/qualcomm/...          classes sombra do SDK (OpMode, LinearOpMode, HardwareMap, Pinpoint)
  com/acmerobotics/...      classes sombra do Dashboard
  org/firstinspires/...     classes sombra do SDK (Pose2D)
libs/ftc-stubs.jar          assinaturas da API do SDK, Pedro e Dashboard
libs/real/                  (opcional) JARs reais; não é versionado
tools/                      ferramentas Python (dexapi.py, prune.py, shadowgen.py)
docs/img/                   capturas usadas neste README
```

Principais classes: `Match` (partida, física das bolas, HIVES, FLOWERS e pontuação), `Robot`, `HiveGeometry`, `StartRules`, `SimpleAI`, `Menu` e `Viewer`; em `sdk`: `SimHardware`, `SimMotor`, `SimServo`, `SimPinpoint`, `OpModeRunner`, `CodeSession`, `TeamCodeBuilder` e `ControllerInput`.

## Como executar

### Requisitos
- **JDK 17 ou superior** (verificado com OpenJDK 21). Um JRE não basta.
- Para usar a interface gráfica, um ambiente com tela.
- Gradle e acesso à internet na primeira sincronização (para baixar o LWJGL), se for usar o Gradle. O repositório não inclui o `gradlew`.

### Pela IDE
1. Abra a pasta do projeto como projeto **Gradle** (Android Studio ou IntelliJ IDEA) e aguarde a sincronização.
2. Execute a classe `biobuzz.Viewer` (método `main`) ou a tarefa Gradle `run`.
3. Na tela inicial, escolha modo, número de robôs, aliança e a posição inicial do AGGRON.

### Pelo terminal (sem Gradle)
Linux e macOS, na raiz do projeto:

```bash
mkdir -p out
find src/main/java -name "*.java" > sources.txt
javac -cp libs/ftc-stubs.jar -d out @sources.txt
java -cp out:libs/ftc-stubs.jar biobuzz.Viewer
```

No Windows, use `;` no lugar de `:` no classpath e gere a lista com `dir /s /b src\main\java\*.java > sources.txt`. Os comandos Linux foram verificados; a variante Windows não foi testada. Executando pelo terminal, o LWJGL não está no classpath, então só o teclado funciona.

### Executar o código da equipe
1. Na tela inicial, escolha **Teste de código**.
2. Informe a pasta `TeamCode/src/main/java` do projeto da equipe e clique em **Compilar TeamCode**.
3. Escolha o `OpMode`, a disposição das rodas e clique em **Iniciar simulação**.
4. Pressione **ENTER** (ou START no controle) para dar o START do `OpMode`.

O teclado funciona como `gamepad1`:

| Teclado | Gamepad |
|---|---|
| W A S D | analógico esquerdo |
| Q / E | analógico direito (giro) |
| Setas | dpad |
| J K L I | A B X Y |
| U / O | bumpers esquerdo e direito |
| ENTER | start |

Um controle físico, quando disponível, tem prioridade sobre o teclado (o primeiro vira `gamepad1` e o segundo `gamepad2`).

### Controle direto do AGGRON (sem executar código)
`W A S D` move, `Q E` gira, `I` liga o intake, `Z` ativa a mira automática na HIVE, `Espaço` atira, `J L` giram a torreta, `U O` ajustam a potência do shooter, `F` projeta ou recolhe o anexo, `N` coloca Nectar (humano), `Y` pula o AUTO (Round). Em qualquer modo: `C` mostra a geometria de colisão, `R` reinicia e `M` volta ao menu.

## Testes

Os testes são programas Java com `main`, sem JUnit. Terminam com código 1 se alguma verificação falhar.

| Suíte | O que cobre | Verificações |
|---|---|---|
| `biobuzz.SelfTest` | regras e pontuação, limiares de virar a HIVE, colisões (robô, bolas, HIVE), intake, FLOWERS e anexo, posições iniciais (G304), modos Round e livre, IA, tela inicial | 82 |
| `biobuzz.sdk.SdkSelfTest` | hardware virtual, Pinpoint, motores e servos, controle (por injeção de estado), execução do `OpMode` de exemplo | 19 |
| `biobuzz.sdk.SdkSelfTest` com `-Dbiobuzz.teamcode=<pasta>` | também compila e executa o TeleOp da equipe (giro, dpad e field centric) | 36 |

A contagem corresponde à execução mais recente. A segunda suíte roda em tempo real (os `OpMode` usam o relógio do sistema), então leva alguns instantes.

```bash
java -cp out:libs/ftc-stubs.jar biobuzz.SelfTest
java -cp out:libs/ftc-stubs.jar biobuzz.sdk.SdkSelfTest
java -Dbiobuzz.teamcode=/caminho/TeamCode/src/main/java -cp out:libs/ftc-stubs.jar biobuzz.sdk.SdkSelfTest
```

Com Gradle, estão configuradas as tarefas `selfTest` e `sdkTest` (esta aceita `-Pteamcode=<pasta>`).

## Limitações e estado atual

### Implementado
Arena, elementos, regras de pontuação e Ranking Points; física de bolas, robôs e colisões; hardware virtual dos dispositivos usados pelo TeleOp da equipe; compilação e execução de OpModes; IA por regras; menu e visualização.

### Funciona parcialmente
- **Código da equipe**: só o TeleOp está coberto por testes. Os demais OpModes de teste iniciam sem exceção, mas não foram validados.
- **Hardware virtual**: só motores, servos e Pinpoint. Os nomes de dispositivo estão fixos para a equipe Atlas; outra equipe precisaria adaptar o `SimHardware`.
- **Controle físico**: a leitura por GLFW foi escrita e verificada por injeção de estado, mas não com um controle real. Sem os JARs do LWJGL, só o teclado funciona.
- **Gradle**: o `build.gradle` está configurado, mas as verificações automatizadas descritas acima foram feitas com `javac` e `java`; não há `gradlew`.
- **Anexo coletor**: os ângulos dos servos não são conhecidos. O modelo assume posição 0 = levantado e 1 = projetado, extensão de 4,43 pol. além da frente e um Pollen derrubado a cada 0,4 s. O intake encostado na FLOWER não retira Pollen (decisão de modelagem).

### Parâmetros físicos estimados
Marcados como `[EST]` no código (`Layout.java`, `SdkParams.java` e `Robot.java`):
- Massa do Pollen e do Nectar e restituição nas colisões. A massa do robô (10,75 kg) vem das constantes do Pedro da equipe.
- Shooter: 28 ticks por volta, diâmetro do flywheel de 4 pol. e eficiência de 0,5 para converter ticks/s em velocidade da bola. Altura de saída de 9,5 pol. e deslocamento da torreta em relação ao centro.
- Torre: 240 graus por segundo com potência 1.
- Velocidades da base (75,17 e 59,33 pol./s), tiradas das constantes do Pedro da equipe; o modelo é linear em relação à potência, sem curva do motor, tensão da bateria nem deslizamento das rodas.

### Elementos da arena que precisam de calibração
- Posições das HIVES, FLOWERS, LOADING ZONES e GARDENS foram lidas das figuras do manual, com erro de alguns polegadas. As CELLs em x = 54 e x = 90 invadem as barras da base da HIVE, o que indica erro na estimativa da posição horizontal das HIVES.
- Altura e posição da abertura das CELLs, largura e altura das barras de base, altura das partes móveis (28 pol.) e área de contato da FLOWER (regra G304).
- Condições de virar a HIVE: o manual não informa quantos lançamentos tombam a HIVE; os limiares usados (8 Pollen, 5 Nectar, 3 + 3, contando os 3 Nectar iniciais) vieram da equipe e não foram validados no campo.

### Regras que faltam ou precisam de validação
- Faltas: só G407, G408 e G410 geram avisos no log, sem penalidade de pontos. As demais não são detectadas.
- Premissas de pontuação a confirmar: CELL, FLOWER e GARDEN pontuam por elemento; o TIP é creditado à aliança dona da HIVE; o bônus do Nectar mais baixo vale uma vez por FLOWER.
- Os limiares de Ranking Points e o restante das regras seguem a leitura do manual TU10 e não foram comparados com partidas reais.

### Não modelado
- Câmera, AprilTags, `VisionPortal` e outros sensores.
- Colisão das bolas com a estrutura da HIVE (as bolas atravessam o frame) e com o garfo do anexo.
- Impacto angular nos robôs e geometria detalhada do robô (o robô é uma caixa).
- Pedro Pathing real (ver acima).

### Ferramentas de geração de stubs
Os scripts de `tools/` foram usados manualmente. A regeneração completa não é reprodutível só com o repositório: `prune.py` lê e escreve em `/tmp` e depende de uma lista de classes iniciais gerada separadamente, e os `.dex` de origem estão no projeto da equipe, que não faz parte deste repositório.

## Licença

Ainda não definida.
