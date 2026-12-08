# Gravação no MongoDB Atlas: passo a passo

O fluxo `flow_nuvem_mongodb.json` (pasta `node-red/`) tem:

- **grava no Atlas** (`insertOne` em `semb2.leituras`) o registro de 15 s, com `ts` salvo como data do MongoDB;
- mostra no próprio nó a contagem de documentos gravados e manda os erros para o debug "ERRO MongoDB";
- **opcional, já ligado:** a cada 30 s lê os últimos 60 registros do banco e desenha o gráfico "Temperatura (lida do MongoDB)" no painel `/dashboard/sala`;
- um ramo do **ThingSpeak**, desativado, como plano B (usa a variável de ambiente `THINGSPEAK_KEY`).

A string de conexão **não fica no JSON**: o nó de configuração tem só `${MONGODB_URI}` no campo URI, e o Node-RED troca pelo valor da variável de ambiente ao iniciar. Dá para exportar e comitar o fluxo sem risco.

## 1. No Atlas (cerca de 10 min)

1. Crie a conta e um cluster **Free**.
2. **Database Access**: crie um usuário com senha. Use a senha gerada pelo botão "Autogenerate" (só letras e números). Caracteres como `@ : / ? #` na senha quebram a string de conexão.
3. **Network Access**: libere `0.0.0.0/0` durante o projeto. Remova depois da apresentação.
4. **Connect, Drivers**: copie a string que começa com `mongodb+srv://` e troque `<db_password>` pela senha do usuário.

## 2. No PC

1. No Node-RED, Manage palette, instale `node-red-contrib-mongodb4`.
2. Feche o Node-RED e abra de novo **pelo PowerShell**, definindo a variável antes:

   ```powershell
   $env:MONGODB_URI="mongodb+srv://usuario:senha@cluster0.xxxxx.mongodb.net/"
   node-red
   ```

   A variável só vale para essa janela do PowerShell. Se abrir outra, defina de novo.
3. Se já tiver importado o fluxo-base antigo (`flow_nuvem_base.json`), apague a aba **NUVEM (base)** (clique duplo na aba, Delete). Depois importe o `flow_nuvem_mongodb.json` (menu, Import, selecionar o arquivo). A aba nova também se chama "NUVEM (base)", porque esse é o nome que está dentro do arquivo. Faça o Deploy.
4. Não abra o nó de configuração "MongoDB Atlas" para colar a string: deixe `${MONGODB_URI}` lá.

## 3. Conferir

- O nó "status da gravacao" mostra "N gravados, ultimo hh:mm:ss", e o N sobe a cada 15 s.
- No Atlas, Browse Collections, `semb2` › `leituras`: um documento novo a cada 15 s.
- No painel, o grupo "Nuvem (MongoDB Atlas)" mostra o gráfico vindo do banco.

Se aparecer algo em **ERRO MongoDB**:

| Mensagem contém | Causa provável |
|---|---|
| `bad auth` / `Authentication failed` | usuário ou senha errados na string |
| `Server selection timed out` / `ETIMEDOUT` | IP não liberado em Network Access, ou rede bloqueando a porta 27017 (algumas redes de universidade fazem isso; teste no hotspot do celular) |
| `querySrv` / `ENOTFOUND` | sem internet ou DNS da rede falhando |
| Erro de URI ao fazer o Deploy | a variável `MONGODB_URI` não foi definida na janela em que o `node-red` foi iniciado |

## 4. Antes de comitar

```powershell
Select-String -Path .\node-red\*.json -Pattern "mongodb\+srv://"
```

Não pode aparecer nada. O fluxo exportado deve ter só `"uri": "${MONGODB_URI}"`.

## Texto para o relatório

Está em [relatorio_nuvem.md](relatorio_nuvem.md), com os números medidos no Atlas.

## O que foi testado

**Antes (Pedro), em Linux:** contêineres Docker (Node-RED 5.0.10, Mosquitto 2, `node-red-contrib-mongodb4` 3.4.0, Dashboard 2.0 1.39.0) e um MongoDB 7 local no lugar do Atlas, junto com o fluxo-base e um simulador do ESP32:

- grava um documento a cada 15 s, com todos os campos;
- para de gravar quando o ESP32 fica offline e volta quando ele fica online;
- o banco caindo gera erro no debug "ERRO MongoDB" sem travar o fluxo, e a gravação volta sozinha quando ele retorna;
- a consulta de leitura (find) devolve os pontos no formato do gráfico.

**Depois (Henrique), no PC com Windows, ESP32 real e Atlas real (cluster Free, 08/12/2026):**

- gravação a cada 15 s, com resposta `acknowledged: true` do Atlas e `err=0`;
- leitura (find) devolvendo os registros e gráfico "Temperatura (lida do MongoDB)" aparecendo no painel;
- funcionou no Wi-Fi de casa e no hotspot do celular;
- a gravação para sozinha quando o ESP32 fica sem conexão (o nó "monta registro" mostra "sem dados novos").

**Não testado:** a rede da sala da apresentação (a porta 27017 pode ser bloqueada em algumas redes) e a falha do banco com o Atlas real (esse teste foi feito só com o MongoDB local).
