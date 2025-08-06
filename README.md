# Guia de Conexão e Exploração do Ambiente Alvo

Este guia detalha o processo para estabelecer uma conexão com o ambiente alvo, realizar testes de conectividade e explorar diretórios usando ferramentas específicas. Siga os passos abaixo cuidadosamente para garantir o sucesso na configuração e exploração.

## Pré-requisitos
- Máquina virtual configurada.
- Arquivo de configuração VPN baixado.
- Ferramentas necessárias: `openvpn`, `ping`, `gobuster`.
- Arquivo `common.txt` (wordlist para enumeração de diretórios).

## Passo 1: Baixar o Arquivo de Configuração VPN
1. Acesse o site do ambiente.
2. Clique na sua **foto de perfil** e selecione a opção **Access**.
3. Na barra lateral esquerda, localize a seção de **Download**.
4. Baixe o arquivo de configuração VPN necessário para conectar ao ambiente.

## Passo 2: Iniciar a Máquina Virtual e Obter o IP
1. Inicie a máquina virtual no ambiente.
2. Feche o terminal que abrir automaticamente no site.
3. Aguarde alguns segundos até que o **IP do alvo** seja exibido. Exemplo: `10.201.122.48`.
   - **Nota**: O IP pode variar. Use o IP fornecido pelo ambiente.

## Passo 3: Estabelecer Conexão VPN
1. No terminal, execute o comando abaixo, substituindo `(nome do seu arquivo)` pelo nome do arquivo VPN baixado:
   ```bash
   sudo openvpn (nome do seu arquivo)
   ```
2. Aguarde até que a conexão VPN seja estabelecida com sucesso.

## Passo 4: Testar a Conexão
1. Para verificar se a conexão está funcionando, execute um teste de ping com o IP do alvo:
   ```bash
   ping 10.201.122.48
   ```
2. Se a saída for semelhante a:
   ```
   64 bytes from 10.201.122.48: icmp_seq=4 ttl=61 time=426 ms
   ```
   a conexão está funcionando corretamente.

3. Abra o navegador e insira o IP do alvo (ex.: `http://10.201.122.48`). Você verá que a página exibe uma conta com saldo negativo.

## Passo 5: Enumeração de Diretórios com Gobuster
1. Baixe o arquivo `common.txt`, que contém uma wordlist para enumeração de diretórios.
2. No terminal, execute o comando abaixo para iniciar a varredura de diretórios:
   ```bash
   gobuster dir -u http://10.201.122.48 -w common.txt
   ```
3. Aguarde a conclusão da varredura. O resultado esperado será semelhante a:
   ```
   Gobuster v3.6
   by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
   ===============================================================
   [+] Url:                     http://10.201.122.48
   [+] Method:                  GET
   [+] Threads:                 10
   [+] Wordlist:                common.txt
   [+] Negative Status codes:   404
   [+] User Agent:              gobuster/3.6
   [+] Timeout:                 10s
   ===============================================================
   Starting gobuster in directory enumeration mode
   ===============================================================
   /css                  (Status: 301) [Size: 173] [--> /css/]
   /fonts                (Status: 301) [Size: 177] [--> /fonts/]
   /images               (Status: 301) [Size: 179] [--> /images/]
   /js                   (Status: 301) [Size: 171] [--> /js/]
   /bank-transfer        (Status: 200) [Size: 4655]
   Progress: 4616 / 4617 (99.98%)
   ===============================================================
   Finished
   ===============================================================
   ```
4. Observe que o diretório `/bank-transfer` é o que nos interessa.

## Passo 6: Acessar o Diretório Restrito
1. No navegador, acesse o diretório `/bank-transfer` adicionando-o ao IP do alvo:
   ```
   http://10.201.122.48/bank-transfer
   ```
2. Uma tela será exibida, que não deveria ser acessível diretamente.

## Passo 7: Próximos Passos
- A partir deste ponto, você está no controle! Sua missão é transferir fundos da conta alvo para a sua.
- Explore a página `/bank-transfer` para identificar possíveis ações ou formulários que permitam realizar a transferência.

## Observações
- Certifique-se de que todos os comandos sejam executados corretamente e que a conexão VPN esteja ativa durante todo o processo.
- Caso encontre erros, verifique se o arquivo VPN está correto e se o IP do alvo foi inserido adequadamente.

Boa sorte na sua missão!