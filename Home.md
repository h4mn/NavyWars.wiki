# NavyWars
Bem-vindo a wiki do NavyWars!

NavyWars é um jogo estilo batalha naval. Está sendo desenvolvido como aprimoramento de um projeto da Disciplina de Programação II do curso de Jogos Digitais da FATEC Americana.

O que começou com um simples trabalho acadêmico agora é usado para aprendizado de desenvolvimento de jogos e treinamento da linguagem C.

## Índice
Índice de itens a serem planejados:

1. Planejar a Interface de Usuário (UI):
 * Tamanho da Tela;
 * Animação da Tela de Abertura;
 * Menus;
 * HUDs (Pontuação e status in-game);
2. Módulo Multiplayer:
 * Configuração da comunicação dos terminais;
 * Protocolo para comunicação;
 * Gerenciamento de troca de mensagens entre terminais;
3. Power-ups;
4. Portabilidade entre sistemas operacionais;

## 1. Interface de Usuário
## 2. Módulo Multiplayer
### Configuração da comunicação dos terminais
A configuração da comunicação entre os terminais se dará pela camada do Socket. O Socket será responsável por configurar e disponibilizar uma comunicação entre os terminais.
Após esta etapa os terminais iniciarão a comunicação através do protocolo convencionado para mensagens do jogo.

### Protocolo para comunicação
Um exemplo que pode ser usado para padronizar a comunicação entre servidor e cliente segue nas tabelas abaixo:
#### Tabela 01: Lista de Comandos
| #   | Binário  | HD   | Comando          | Parâmetro    | 
|-----|----------|------|------------------|--------------| 
| 10  | 00001010 | 0x0A | Iniciar Sessão   |              | 
| 11  | 00001011 | 0x0B | Sessão OK        | id           | 
| 20  | 00010100 | 0x14 | Qual Jogador     |              | 
| 21  | 00010101 | 0x15 | Nome do Jogador  | nome         | 
| 50  | 00110010 | 0x32 | Míssel Lançado   | coordenada   | 
| 51  | 00110011 | 0x33 | Efeito do Míssel | acerto / mar | 
| 60  | 00111100 | 0x3C | Pausar Jogo      |              | 
| 61  | 00111101 | 0x3D | Jogo Pausado     | 1 / 0        | 
| 90  | 01011010 | 0x5A | Finalizar Jogo   |              | 
| 91  | 01011011 | 0x5B | Jogo Finalizado  | 1 / 0        | 
| 100 | 01100100 | 0x64 | Algum Problema   |              | 

#### Tabela 02: Composição da Chave
| Salt      | Destinatário  | Comando | Chave MD5                        | 
|-----------|---------------|---------|----------------------------------| 
| Senha1234 | 192.168.0.100 | 0x0A    | fefc6dbdad06c52a974b5df1800cc5d2 | 
| Senha1234 | 192.168.0.200 | 0x0B    | 9ac1d10a7bfb70fd7e1a50285bda2bcc | 
| Senha1234 | 192.168.0.100 | 0x14    | 375ca183de75829ff8209b6e3473d8f0 | 
| Senha1234 | 192.168.0.200 | 0x15    | 3ffc1db24d955f64e844b91b8a9b0a30 | 

#### Tabela 03: Envelope da Mensagem
| Cabeçalho (128)                  | Carga (256)  | Checksum (128)                   | 
|----------------------------------|--------------|----------------------------------| 
| fefc6dbdad06c52a974b5df1800cc5d2 | 201712212027 | b3388e6b3a76fc9785d6ebf6409cb963 | 
| 9ac1d10a7bfb70fd7e1a50285bda2bcc | 200          | 11bdfef6414445d24c11dca48de65cfc | 
| 375ca183de75829ff8209b6e3473d8f0 | Request      | ef0ad9a5e79d239285f8e8a348308d70 | 
| 3ffc1db24d955f64e844b91b8a9b0a30 | Player Name  | 756041ada4f8ab6984aa4f431a1d9dcf | 

### Troca de Mensagens
A troca de mensagem se dará no formato de Requests e Responses.
O terminal configurado como cliente fará uma requisição inicial denominada **Inicialização de Sessão**. 
Na preparação da resposta o terminal configurado como servidor usará informações conhecidas apenas pelos dois terminais como uma Palavra Chave usada como função **Salt**, o **IP de Destino** para as mensagens e a representação **Hexadecimal do Comando** da Tabela de Comandos disponíveis no protocolo. 
Com estas três informações conhecidas por ambos os terminais o servidor responderá com um hash MD5 das três informações concatenadas como **Chave de Conexão**. Esta informação significará uma chave de segurança entre os dois terminais.
Recebendo esta chave o cliente refaz a concatenação das três informações e compara com o hash, como é conhecidas as três informações o hash recebido pelo cliente deve casar. 
Se tanto o hash recebido quanto o hash refeito no terminal cliente forem iguais o cliente armazena o código para fazer conferência em todas as trocas e responde com um **Status OK**, fazendo o servidor salvar esta chave também.