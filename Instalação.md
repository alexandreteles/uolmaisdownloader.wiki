UOL Mais Downloader é um software escrito em Python 2, logo, é necessário que haja uma instalação ativa do Python em seu sistema operacional. Aqui partimos do pressuposto de que você usa uma distribuição Linux com um gerenciador de pacotes (APT, Yum, Packman, etc). Abaixo apresentamos os passos de instalação numa máquina Fedora Workstation 21:

* Verifique se o Python está instalado em seu sistema operacional: `which python`

Se você vir uma mensagem como `/usr/bin/python` isto significa que o Python está instalado em seu SO. Agora, se a mensagem que você vê é como essa: `/usr/bin/which: no python in (/usr/lib64/ccache:/usr/local/bin:/usr/local/sbin:/usr/bin:/usr/sbin:/bin:/sbin:/home/user/.local/bin:/home/user/bin)` isto significa que você

* Caso você tenha o Python instalado, pule para a próxima etapa. Caso não, execute como root: `# yum install python -y`

É muito improvável que você não possua o Python instalado por default, no entanto, isto pode acontecer em instalações mínimas.

* Instale os módulos necessários executando como root: `# yum install python-pip` e em sequência `# pip install beautifulsoup4 && pip install pexpect`

* Instale o aria2, executando como root: `yum install aria2`

* Baixe a última versão do aplicativo em: [https://github.com/alexandreteles/uolmaisdownloader/releases](https://github.com/alexandreteles/uolmaisdownloader/releases) e extraia no diretório de sua escolha usando `unzip` se você baixou o arquivo zipado ou `tar zxvf` se você baixou o container .tar.gz

* Entre no diretório no qual você extraiu a aplicação usando `cd` e então teste o funcionamento executando `./downloader.py --versao` ou `./downloader.py --help`

Para aprender a usar a aplicação, prossiga para a página de [uso do aplicativo](https://github.com/alexandreteles/uolmaisdownloader/wiki/Uso-do-Aplicativo).