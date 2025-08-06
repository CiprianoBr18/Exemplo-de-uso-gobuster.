# Exemplo-de-uso-gobuster.]
# Guia Prático: Uso do Gobuster em um Ambiente de Laboratório 🚀

## Descrição
Este guia detalha como se conectar a um ambiente de laboratório (como o TryHackMe) e utilizar o **Gobuster** para enumerar diretórios em um alvo específico. Ideal para estudantes de cibersegurança que desejam aprender técnicas de pentest de forma segura e controlada. :lock:

## Requisitos
- Sistema operacional com suporte a VPN (ex.: Linux, Windows com OpenVPN).
- Gobuster instalado.
- Arquivo de configuração VPN fornecido pelo laboratório.
- Wordlist `common.txt` (disponível para download).

![TryHackMe](https://img.shields.io/badge/TryHackMe-Active-green)
![Gobuster](https://img.shields.io/badge/Gobuster-v3.6-blue)

## Passo 1: Conexão ao Ambiente :globe_with_meridians:

### Download do Arquivo VPN
1. Faça login no site do laboratório (ex.: TryHackMe).
2. Clique na sua **foto de perfil** (canto superior direito) e selecione **Access**.
3. Na barra lateral esquerda, localize a seção de **Download** e baixe o arquivo de configuração VPN necessário para estabelecer a conexão com o IP alvo.

### Iniciar a Máquina Virtual
1. Inicie a máquina virtual fornecida pelo laboratório.
2. Feche o terminal que abrir automaticamente no site.
3. Aguarde alguns segundos até que o IP do alvo seja exibido. No meu caso, o IP foi **10.201.122.48**.
   - **Nota**: Testar esse IP diretamente no navegador não exibirá uma página, pois a conexão VPN é necessária.

### Estabelecer a Conexão VPN
1. Abra o terminal e conecte-se usando o arquivo VPN baixado:
   ```bash
   sudo openvpn nome_do_seu_arquivo.ovpn

Substitua nome_do_seu_arquivo.ovpn pelo nome do arquivo baixado.


Aguarde até que a conexão seja estabelecida (mensagem de sucesso será exibida).

Testar a Conexão

Verifique se a VPN está funcionando com o comando ping:
bash
