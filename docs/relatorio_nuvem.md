# Armazenamento de dados em nuvem

## Objetivo

O trabalho exige que os dados do sistema sejam guardados em um banco de dados na nuvem. Os valores medidos pelo ESP32 já chegam ao Node-RED pelo MQTT (Mosquitto); esta etapa faz o Node-RED gravar esses valores em um banco hospedado na internet e lê-los de volta para exibir no painel.

## Escolha do serviço

Comparamos três serviços com plano gratuito, usando os limites publicados nas páginas oficiais de cada um, consultadas em 04/12/2026.

| Serviço | Limites do plano gratuito | Observação para o projeto |
|---|---|---|
| MongoDB Atlas (cluster Free) | 0,5 GB de armazenamento; 500 conexões; 100 operações por segundo; 10 GB de tráfego de entrada e de saída a cada 7 dias | Banco de dados de verdade, consultável de volta; nó `node-red-contrib-mongodb4` (versão 3.4.0) |
| ThingSpeak | intervalo mínimo de 15 s por canal; 3 milhões de mensagens por ano; 4 canais; 8 campos por mensagem; uso não comercial | Simples, mas é plataforma de séries temporais, não um banco que se consulta livremente |
| InfluxDB Cloud (Serverless, gratuito) | retenção de 30 dias; 5 MB de escrita a cada 5 minutos; 2 buckets | O nó `node-red-contrib-influxdb` 0.7.0 não é atualizado há mais de 3 anos e só suporta InfluxDB 1.x e 2.0 |

Escolhemos o **MongoDB Atlas**. O ThingSpeak ficou como plano B: o fluxo traz um ramo pronto para ele, desativado, que usa os 8 campos que o registro tem.

## Arquitetura

O ESP32 publica os sensores a cada 2 s e os estados ao mudar, nos tópicos `semb2/sala/...` do Mosquitto. No Node-RED, um nó MQTT escuta todos esses tópicos e guarda o último valor de cada um. A cada 15 s, uma função junta esses valores em um único registro e o envia ao Atlas por um nó `insertOne`, na coleção `leituras` do banco `semb2`. O registro só é gravado se o ESP32 estiver online e se a temperatura tiver chegado nos últimos 20 s; assim, o banco não recebe leituras velhas repetidas quando o ESP32 está desligado.

| Campo | Tipo | Origem |
|---|---|---|
| `ts` | data | relógio do PC, no momento da gravação |
| `temperatura` | número (°C) | BMP180 |
| `pressao` | número (hPa) | BMP180 |
| `luminosidade` | número (0 a 4095) | LDR |
| `distancia` | número (cm) | HC-SR04 |
| `presenca` | booleano | distância menor que 30 cm |
| `luz`, `ventilador` | booleano | estado das saídas |
| `modo` | texto | `AUTO` ou `MANUAL` |

Para provar que o dado está de fato no banco, o fluxo faz o caminho inverso: a cada 30 s consulta os últimos 60 registros do Atlas (`find`, ordenado por `ts`) e desenha o gráfico "Temperatura (lida do MongoDB)" no painel, ao lado dos gráficos que vêm direto do MQTT. Erros do banco vão para um nó de depuração próprio e não interrompem o resto do fluxo.

## Dimensionamento

Com um registro a cada 15 s, são 86.400 s ÷ 15 s = 5.760 documentos por dia. Cada documento tem entre 150 e 180 bytes. A soma dos campos em formato BSON, que é o formato de armazenamento do MongoDB, dá cerca de 155 bytes (cálculo nosso, com os nomes dos campos e o `_id`), e o tamanho de dados medido no Atlas, 8,93 kB para a coleção `semb2.leituras` com algumas dezenas de documentos, é compatível com essa faixa. Isso resulta em 0,86 a 1,04 MB por dia, ou seja, cerca de 1 MB por dia.

O cluster do plano gratuito tem 512 MB, dos quais 142,36 MB já estavam ocupados pelo conjunto de exemplo que o Atlas carrega na criação (valor lido na tela de visão geral do cluster, em 08/12/2026). Restam cerca de 370 MB, o que dá mais de 350 dias de gravação contínua nesse ritmo. A carga de operações também fica muito abaixo do limite: uma gravação a cada 15 s e uma leitura a cada 30 s somam 0,1 operação por segundo, contra 100 permitidas.

## Segurança

A string de conexão do Atlas contém usuário e senha, e o repositório do projeto é público. Por isso ela não está no fluxo exportado: o nó de configuração guarda apenas `${MONGODB_URI}`, e o valor vem de uma variável de ambiente definida no PowerShell antes de iniciar o Node-RED. O `segredos.h` do firmware, com as credenciais do Wi-Fi, também fica fora do Git.

Há duas limitações assumidas, adequadas a um trabalho de bancada e que precisariam mudar em uso real. A lista de acesso do Atlas aceita qualquer endereço (`0.0.0.0/0`), porque o IP do computador muda a cada rede (casa, hotspot, universidade); a proteção fica só no usuário e na senha, e a liberação deve ser removida ao fim do projeto. O Mosquitto roda em rede local com `allow_anonymous true`, sem autenticação.

## Testes e resultados

Os testes foram feitos em 08/12/2026, com o ESP32 real, o Mosquitto e o Node-RED no mesmo PC com Windows e o cluster Free do Atlas. O nó de gravação registrou respostas `acknowledged: true` com o `insertedId` de cada documento e nenhum erro. O nó de leitura devolveu os registros gravados (chegou a ler 48 em uma única consulta, cujo limite é 60), e o gráfico "Temperatura (lida do MongoDB)" apareceu no painel. O resultado se repetiu com o PC e o ESP32 no Wi-Fi de casa e no hotspot do celular. Quando o ESP32 ficou sem conexão, o fluxo parou de gravar sozinho e retomou quando ele voltou. O comportamento do fluxo com o banco indisponível foi testado só com um MongoDB local, em simulação: o erro aparece no depurador e a gravação volta sozinha quando o banco retorna.

## Limitações

A gravação depende de o PC com Mosquitto e Node-RED estar ligado: o ESP32 não escreve direto na nuvem. A taxa de 15 s foi escolhida por ser o mínimo aceito pelo ThingSpeak, o plano B, e é suficiente para temperatura, luminosidade e presença nesta aplicação. Ainda não testamos a rede de onde o trabalho será apresentado, e redes institucionais às vezes bloqueiam a porta 27017 usada pelo Atlas; nesse caso, o ramo do ThingSpeak, que usa HTTPS comum, é a alternativa.
