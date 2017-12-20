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
### Protocolo para comunicação
Um exemplo que pode ser usado para padronizar a comunicação entre servidor e cliente segue nas tabelas abaixo:
#### Lista de Comandos
| #   | Binário  | HD   | Comando       | Tipo      | Parâmetro #1 | Parâmetro #2 | Parâmetro #3 | Parâmetro #4 | Parâmetro #5 | 
|-----|----------|------|---------------|-----------|--------------|--------------|--------------|--------------|--------------| 
| 10  | 00001010 | 0x0A | sessão        | cabeçalho | data início  | hora início  | ip local     | porta local  | id           | 
| 20  | 00010100 | 0x14 | jogador       | iteração  | nome         |              |              |              |              | 
| 50  | 00110010 | 0x32 | lançou missel | request   | coordenada   |              |              |              |              | 
| 51  | 00110011 | 0x33 | acertou       | response  |              |              |              |              |              | 
| 52  | 00110100 | 0x34 | errou         | response  |              |              |              |              |              | 
| 60  | 00111100 | 0x3C | pausou        | request   |              |              |              |              |              | 
| 90  | 01011010 | 0x5A | fim de jogo   | request   |              |              |              |              |              | 
| 200 | 11001000 | 0xC8 | erro          |           | número       | descrição    |              |              |              | 
#### Envelope da Mensagem
