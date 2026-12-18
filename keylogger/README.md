## Questionamentos

1. Vai ficar em execução em segundo plano?
2. Toda vez que o usuário digitar uma tecla, o programa vai capturar essa tecla?
3. O que for digitado, será gravado em um arquivo.txt
4. O arquivo irá exibir todo o buffering do teclado de forma sequencial

# NOTA: O ambiente que foi utilizado difere do apresentado pela professora Isadora Ferrão, no caso utilizei Kali Linux e tive que fazer adaptações as quais serão apresentadas abaixo
1. Instalação do venv
    a. Foi utilizado isso, pois pelo que eu entendi a bíblioteca de python do Kali vem com um pacote específico de utilitários e recomenda-se a utilização de bíbliotecas fora desse padrão em ambiente virtual para não quebrar o "lacre"
2. Abra o terminal e digite os seguintes comandos
    a. Certifique-se que está no diretório correto, na dúvida pwd e vá usando cd até chegar no diretório desejado
    
    b. sudo apt update && sudo apt install -y python3-venv
cd /home/kydrak/Documents/Github/cybersecurity/malwareproject <!-- Há de mudar o caminho que está sendo usado no diretório, no meu caso eu já criei e dei upload direto no git para manter o meu portifólio -->
    
    c. <!-- Ativando o ambiente virtual --> python3 -m venv venv
source venv/bin/activate
    
    d.<!--Ativando o venv antes de rodar o script(toda vez que reiniciar o vscode precisará fazer isso)  -->
    cd /home/kydrak/Documents/Github/cybersecurity/keylogger 
    source venv/bin/activate
    python3 keylogger.py

# Entrando em configuração remota
<!-- Instalando a biblioteca SMTPLIB -->
pip install secure-smtplib

