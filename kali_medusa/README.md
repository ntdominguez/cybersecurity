# Kali Linux e utilização de ferramentas

## Password Spreading e Credential Stuffing
Password Spreading - Recurso utilizado para evitar bloqueios automatizados de tentativa de força bruta, utilizando uma senha para múltiplos usuários, evitando o bloqueio por múltiplas tentativas e evitando comportamento suspeito

Credential Stuffing
Utilização de senhas vazadas em múltiplas plataformas ou sites, vantagem é a utilização de senhas que muitas das vezes são repetidas em múltiplas plataformas por um mesmo usuário

## Ferramentas Aprendidas
Hydra,Ncrack, John, WPScan, Patator

Hydra - Ferramenta versátil na qual possui ampla compatbilidade com mais de 50 protocolos, possibilidade de atacar utilizando banco de dados, com a utilização de múltiplas senhas ao mesmo tempo
Desvantagem: Ataque offline ineficiente

NCrack - Ferramenta dos mesmos desenvolvedores do Nmap, detecta serviços antes de iniciar um ataque, otimização de latência e largura de banda, seu principal uso é para redes corporativas ou redes maiores, há também a possibilidade de utilizar o modo Stealth
Desvantagem: Não é tão boa quando se trata de html, forms e tokens

John - Utilizado principalmente para hash break, lida bem com arquivos offline e é utilizando principalmente em análise forense
Desvantegem: Não serve para ataques via rede
Nota: Hash significa dados, geralmente criptografados, que há a possibilidade de "reverter" na força bruta a criptografia.

WPScan - Ferramenta especializada para ataques em Wordpress, consegue detectar vulnerabilidades, plugins, temas desatualizados, ferramenta de força bruta e consegue atacar formulários de login também.
Desvantagem: Só wordpress

Patator - Ferramenta mais robuscada devido a sua alta personalização, se destaca pela capacidade de ajustes finos e customização
Desvantagem: Não gera resultados rápidos e exige um grau de conhecimento maior

Medusa - Ferramenta de ampla compatibilidade co mos diversos protocolos, consegue utilizar múltiplos threads(simulação de pessoas logando)
Desvantagem: Não é ideal para ataque web

