# NerdMiner AxeHub — Rui Fix v5

Firmware comunitário para **mineração solo educativa de Bitcoin (BTC)** num **ESP32-2432S028R / CYD 2.8" (Cheap Yellow Display)**, com o monitor AxeHub melhorado, API local e correções de estabilidade específicas para este hardware.

> **Modelo alvo principal e testado:** ESP32-2432S028R / CYD 2.8", ecrã ILI9341 320×240, ESP32 clássico a 240 MHz.
>
> **Para que serve:** transforma esta placa ESP32 num pequeno NerdMiner que recebe trabalhos Stratum de uma pool solo, calcula hashes SHA-256 e mostra no ecrã o estado da mineração, shares, best difficulty, rede Bitcoin e diagnóstico do dispositivo.

Este projeto é **educativo / “lottery miner”**. O hashrate de um ESP32 é extremamente pequeno quando comparado com ASICs Bitcoin. Não existe garantia de rendimento nem de encontrar um bloco.

---

## O que é a Rui Fix v5

A v5 mantém a base de mineração que ficou estável na v4 e melhora sobretudo o **monitor do CYD 2.8"**.

### Correções de estabilidade incluídas

- correção de memória/stack do AsyncTCP para a API AxeHub arrancar de forma fiável;
- correção do `POST /coin` para persistir a seleção BTC sem rebentar a stack;
- tarefa de rede `AxhFetch` com stack maior para evitar `Stack canary watchpoint triggered`;
- serialização das consultas TLS/HTTPS e libertação de buffers entre pedidos;
- no ESP32-2432S028R, a consulta HTTPS opcional de estatísticas de `pool.nerdminers.org/users/...` é evitada e o monitor usa métricas locais, impedindo o ciclo de reboot observado no CYD;
- **Stratum em `pool.nerdminers.org:3333` continua independente e não é desativado**.

### Monitor v5

A interface AxeHub tem quatro páginas:

1. **MINING**
   - hashrate atual;
   - média de 1 minuto e 5 minutos;
   - HW + SW hashrate;
   - pool `ONLINE/OFFLINE`;
   - RSSI Wi‑Fi;
   - shares aceites / rejeitadas;
   - Best Diff da sessão;
   - dificuldade da pool;
   - blocos válidos encontrados;
   - uptime.
2. **BTC NETWORK**
   - dados de rede Bitcoin e preço, quando os endpoints HTTPS estão disponíveis.
3. **SYSTEM / DIAGNOSTICS**
   - estado da pool;
   - dificuldade;
   - latência/idade dos dados;
   - Wi‑Fi/IP;
   - heap livre/mínimo;
   - CPU;
   - temperatura da placa quando suportada;
   - uptime, shares e blocos.
4. **PRICE / TIME CHART**
   - relógio e gráfico de preço.

Se `valid_blocks > 0`, a interface mostra um aviso grande **BLOCK FOUND!**.

---

## Hardware recomendado

### Alvo desta edição

**ESP32-2432S028R (CYD 2.8")**

- resolução: 320×240;
- controlador TFT: ILI9341;
- CPU: ESP32 clássico, 240 MHz;
- USB série normalmente via CH340;
- botão lógico principal: GPIO 0;
- microSD é opcional; mensagens de erro de SD são normais quando não existe cartão inserido.

### Botão no CYD

Nesta configuração de um botão:

- **clique curto:** muda de página;
- **duplo clique:** muda a rotação do ecrã;
- **pressão longa (~5 s):** repõe a configuração e volta ao modo de configuração.

O botão físico `RST/RESET` reinicia a placa.

---

## Resultados observados no hardware testado

Num ESP32-2432S028R real a 240 MHz, esta edição foi observada a trabalhar tipicamente na zona de **~650–700 KH/s**, com funcionamento contínuo superior a 10 horas e shares aceites pela pool.

Isto é apenas um resultado de teste de uma unidade. O valor real varia com firmware, pool, carga de rede e hardware.

---

## Conceitos do ecrã

### KH/s

`KH/s` = **kilohashes por segundo**.

- 1 KH/s = 1.000 hashes/s
- 700 KH/s = 700.000 hashes/s

### SHARE A / R

- `A` = shares **aceites** pela pool;
- `R` = shares **rejeitadas**.

Exemplo `4 / 0` significa 4 shares aceites e 0 rejeitadas.

Uma share aceite **não é um bloco Bitcoin**.

### BEST DIFF

É a melhor dificuldade atingida por uma tentativa da sessão. É um “recorde pessoal” do minerador, não uma barra de progresso.

### BLOCKS

`BLOCKS 0` é normal. Se passar para `1`, a firmware registou um candidato/bloco válido. Confirme sempre também na pool e num explorador Bitcoin.

---

## Instalação rápida no Windows

### Requisitos

- Windows 10/11;
- Python 3;
- driver CH340 instalado, quando necessário;
- cabo USB de dados;
- PowerShell;
- placa visível numa porta como `COM3`.

### 1. Descobrir a porta COM

```powershell
[System.IO.Ports.SerialPort]::GetPortNames()
```

### 2. Compilar e gravar

Abra o PowerShell na pasta do projeto e execute:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\build_flash_windows.ps1 -Port COM3
```

Troque `COM3` pela sua porta.

Existe também o atalho:

```powershell
.\build_flash_COM3.ps1
```

que chama o mesmo processo diretamente para COM3.

O script instala/atualiza PlatformIO, compila o ambiente `ESP32-2432S028R` e grava a firmware.

Procure no final:

```text
ESP32-2432S028R  SUCCESS
```

Guia detalhado: [`docs/INSTALACAO_WINDOWS.md`](docs/INSTALACAO_WINDOWS.md).

---

## Primeira configuração

Depois de uma instalação limpa, o NerdMiner pode abrir um ponto de acesso para configuração.

- AP padrão: `NerdMinerAP`
- password padrão: `MineYourCoins`

Configure:

- Wi‑Fi 2.4 GHz;
- endereço público BTC para receber eventual recompensa;
- pool e porta;
- password da pool, normalmente `x` quando a pool assim o indicar;
- timezone.

> **Nunca coloque seed phrase, private key ou password da carteira neste projeto.** O NerdMiner só precisa do **endereço público BTC**.

Mais detalhes: [`docs/CONFIGURACAO.md`](docs/CONFIGURACAO.md).

---

## BTC vs BC2 no ecrã

O selector `CoinTicker` controla **os dados de rede apresentados no ecrã** (altura, preço, dificuldade global etc.). Ele **não substitui a configuração Stratum da pool**.

Em instalações antigas/frescas do AxeHub, o ticker pode surgir como `BC2`. Para mudar o monitor para BTC pela API:

```powershell
$ip = "192.168.1.100"   # troque pelo IP do seu NerdMiner
$headers = @{"X-AxeHub-Compat"="1"}
$body = '{"ticker":"BTC"}'
Invoke-RestMethod -Uri "http://$ip/api/axehub/v1/coin" -Method POST -Headers $headers -ContentType "application/json" -Body $body
```

Confirmar:

```powershell
Invoke-RestMethod -Uri "http://$ip/api/axehub/v1/coin" -Headers $headers
```

Ou use:

```powershell
.\set_btc_display.ps1 -Ip 192.168.1.100
```

---

## Verificar se está a minerar

A API AxeHub está em:

```text
http://<IP_DO_NERDMINER>/api/axehub/v1
```

Todas as chamadas precisam do cabeçalho:

```text
X-AxeHub-Compat: 1
```

Exemplo PowerShell:

```powershell
$ip = "192.168.1.100"
$headers = @{"X-AxeHub-Compat"="1"}
$info = Invoke-RestMethod -Uri "http://$ip/api/axehub/v1/info" -Headers $headers

$info.hardware.uptime_s
$info.hashing.current_khs
$info.hashing.average_1m_khs
$info.hashing.average_5m_khs
$info.hashing.hw_khs
$info.hashing.sw_khs
$info.hashing.shares_accepted
$info.hashing.shares_rejected
$info.hashing.best_diff
$info.hashing.valid_blocks
$info.pool.primary.active
$info.pool.primary.difficulty
```

Também pode usar:

```powershell
.\check_axehub.ps1 -Ip 192.168.1.100
```

Documentação completa da API: [`AXEHUB_API.md`](AXEHUB_API.md).

---

## Como saber se encontrou uma share ou um bloco

### Share aceite

No ecrã MINING:

```text
SHARES A / R
1 / 0
```

Ou API:

```powershell
$info.hashing.shares_accepted
```

### Bloco válido

API:

```powershell
$info.hashing.valid_blocks
$info.lottery.blocks_found
```

Se houver um valor maior que zero, confirme também na pool e na blockchain.

---

## Monitor série

Para diagnóstico simples no Windows:

```powershell
$port = [System.IO.Ports.SerialPort]::new("COM3",115200,[System.IO.Ports.Parity]::None,8,[System.IO.Ports.StopBits]::One)
$port.Open()
while ($true) {
    $t = $port.ReadExisting()
    if ($t) { Write-Host -NoNewline $t }
    Start-Sleep -Milliseconds 100
}
```

Parar com `Ctrl+C`.

**Feche/liberte a porta COM antes de voltar a gravar firmware.**

---

## Problemas comuns

### `404 Not Found` na API

Normalmente falta o cabeçalho:

```powershell
$headers = @{"X-AxeHub-Compat"="1"}
```

### `Access to COM3 denied`

Outro programa está a usar a porta. Feche Web Flasher, Arduino Serial Monitor, PlatformIO Monitor e outros PowerShell com a COM aberta.

### Mensagens `sdcard_mount` / `Card Failed`

Podem aparecer quando não existe microSD. Não impedem a mineração.

### `SSL - Memory allocation failed`

O ESP32 tem RAM limitada. Esta Rui Fix reduz concorrência TLS no CYD e evita o endpoint de stats de pool que causava instabilidade. Se ainda ocorrer, consulte [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md).

### Reboots com `Stack canary watchpoint triggered (AxhFetch)`

Era o problema principal corrigido nesta linha Rui Fix. Se voltar a acontecer, envie o log série completo e a versão exata compilada.

---

## Estrutura do repositório

```text
nerdminer-axehub-Rui-fix-v5/
├─ src/                         código da firmware
├─ boards/                      definições PlatformIO
├─ lib/                         bibliotecas incluídas
├─ docs/                        guias desta edição
├─ AXEHUB_API.md                documentação da API AxeHub
├─ README.md                    este guia
├─ README_ORIGINAL_AXEHUB.md    README original preservado
├─ CHANGELOG_RUI.md             alterações Rui Fix
├─ PATCH_NOTES_RUI.txt          notas técnicas da v5
├─ build_flash_windows.ps1      build + flash genérico Windows
├─ build_flash_COM3.ps1         atalho para COM3
├─ check_axehub.ps1             diagnóstico rápido da API
├─ set_btc_display.ps1          muda dados de rede do monitor para BTC
├─ platformio.ini               ambientes e flags de compilação
└─ LICENSE                      licença MIT herdada do projeto base
```

---

## Publicar no GitHub

O ZIP já está preparado como repositório. Guia passo a passo:

[`docs/PUBLICAR_NO_GITHUB.md`](docs/PUBLICAR_NO_GITHUB.md)

Descrição curta sugerida para o GitHub:

> NerdMiner AxeHub Rui Fix v5 para ESP32-2432S028R/CYD 2.8": solo BTC miner educativo com ~700 KH/s, API local, monitor avançado e correções de estabilidade para AsyncTCP/TLS.

Tópicos sugeridos:

```text
nerdminer bitcoin esp32 esp32-2432s028r cyd axehub solo-mining platformio sha256
```

---

## Origem, créditos e licença

Esta edição deriva de:

- **NerdMiner_v2 / BitMaker-hub** — projeto base;
- **NerdMiner — AxeHub Edition / dwespl** — API, layouts e extensões AxeHub;
- **Rui Fix v5** — integração, correções de estabilidade específicas do CYD 2.8" e monitor v5 desta distribuição.

O README original da base AxeHub/upstream foi preservado em [`README_ORIGINAL_AXEHUB.md`](README_ORIGINAL_AXEHUB.md).

Licença: **MIT**, conforme [`LICENSE`](LICENSE).

---

## Segurança e privacidade

Antes de publicar um fork:

- não inclua password do Wi‑Fi;
- não inclua seed phrase ou private key;
- verifique ficheiros de configuração locais;
- um endereço BTC público pode ser publicado tecnicamente, mas pode reduzir a privacidade financeira — use um placeholder no repositório se preferir.

Consulte [`SECURITY.md`](SECURITY.md).

---

## Aviso

Este software é fornecido para experimentação e aprendizagem. Mineração solo num ESP32 tem probabilidade extremamente baixa de encontrar um bloco Bitcoin. Não trate o projeto como investimento garantido ou fonte previsível de rendimento.
