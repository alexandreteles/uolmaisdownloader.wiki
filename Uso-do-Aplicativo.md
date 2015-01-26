# Lista de Argumentos

Uso: downloader.py 
`[-h] [--criarmeta] [--arquivometa ARQUIVOMETA] [--usararia2] [--aria2c ARIA2C] [--emparalelo EMPARALELO] [--versao] arquivoentrada diretoriodestino`


**Argumentos Posicionais:**

  arquivoentrada

  `Caminho para o arquivo contendo os links para download`

  diretoriodestino

  `Caminho para o diretório destino dos arquivos baixados`


**Argumentos Opcionais:**


  -h, --help            `Mostra essa ajuda e sai do aplicativo.`


  --criarmeta           

  `Cria um arquivo de metalinks para download com o aria2 no diretório de saída. Não efetua nenhum dowload.`


  --arquivometa ARQUIVOMETA

  `Nome do arquivo de metalinks a ser salvo no diretório destino (válido somente se usado com '--criarmeta')`


  --usararia2           

  `Define se o aria2 será utilizado para download (usado para downloads concorrentes).`


  --aria2c ARIA2C       

  `Caminho para o binário do aria2, usado para downloads concorrentes (válido somente se usado com '--usararia2').`


  --emparalelo EMPARALELO

  `Número de downloads concorrentes. Padrão = 5 (válido somente se usado com '--usararia2').`


  --versao
  `Imprime a versão do programa.`

# Formato do arquivo de links

O arquivo de links deve conter SOMENTE linhas com os links para a página de visualização do vídeo no UOL Mais. Um arquivo de links pode ter qualquer extensão, importando apenas que os links sejam separados por um enter, estando CADA LINK EM UMA LINHA. Ex.:

>http://mais.uol.com.br/view/hgnxfcn9g4qz/xxxholic-episodio-01-visite--wwwdownanimesbrcom-04024C193660E4892326?types=A&
<br>
>http://mais.uol.com.br/view/d8c139bvd63t/com-gol-de-samir-fla-bate-o-sao-paulo-em-manaus-04020C9B3464D4995326?types=A


# Exemplos de uso

## Efetuando download simples de uma lista de links
`./downloader.py /caminho/para/o/arquivo/de/links /caminho/para/o/diretorio/destino`

## Gerando um arquivo de metalinks para ser utilizado com o aria2
`./downloader.py --criarmeta --arquivometa metalinks.txt /caminho/para/o/arquivo/de/links /caminho/para/o/diretorio/destino`

## Efetuando o download concorrente de uma lista de links
`./downloader.py --usararia2 --aria2c usr/bin/aria2c /caminho/para/o/arquivo/de/links /caminho/para/o/diretorio/destino`

## Efetuando o download concorrente de uma lista de links com 10 downloads simultâneos
`./downloader.py --usararia2 --aria2c usr/bin/aria2c --emparalelo 10 /caminho/para/o/arquivo/de/links /caminho/para/o/diretorio/destino`