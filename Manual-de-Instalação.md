### Instalar AVAPolos na Instituição que oferece os cursos (IES) 

Esta seção contém os procedimentos necessários para realizar a instalação da solução AVAPolos. Para evitar quaisquer transtornos futuros, siga atentamente os passos aqui descritos. Se você seja desenvolvedor acesse a página de [customização da instalação](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/Customizando-a-Instala%C3%A7%C3%A3o)
Caso ainda não possua o arquivo de instalação, realize o download do instalador através do site http://avapolos.c3.furg.br/. Ou pelo comando em um terminal Linux,
```
 wget avapolos.c3.furg.br -O avapolos0.1beta.sh
```

Execute os comandos abaixo para dar início ao processo de instalação (é necessáro ter privilégios de administrador do sistema Linux).
```
sudo bash avapolos0.1beta.sh
```

Em seguida o instalador perguntará se deseja prosseguir com a instalação. Digite "sim" para prosseguir e "nao" para cancelar a instalação.

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/fd87fa55ee62af38b98e6296e56b0739/installl.png)

Ao finalizar, acesse no navegador o endereço:
```
 http://menu.avapolos/
```
No menu principal são mostrados os serviços presentes na solução AVAPolos. Por padrão estão presentes os serviços [eduCAPES](https://educapes.capes.gov.br/), [MediaWiki](https://www.mediawiki.org/wiki/MediaWiki), [Moodle](https://docs.moodle.org/all/pt_br/P%C3%A1gina_principal) e [Downloads](http://downloads.avapolos/) da ferramenta moodle disponíveis para diferentes sistemas operacionais. 

Acesse o moodle através do menu circulado na imagem.


![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/028b890587ac12e3a3be290eafa66772/acs1.png)

Em seguida selecione a ferramenta moodle 

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/d9cbfa78b0c7a040793d1602867962f1/acs2.png)

A senha e login padrão de acesso como administrador são:

```
 admin
 Admin@123
```

É fortemente recomendável que a senha de administrador seja alterada. A partir da instalação é possível executar procedimentos administrativos do moodle, como por exemplo, incluir cursos e cadastrar usuários. 

Para obter instruções de utilização da ferramenta acesse o [manual de utilização](https://github.com/C3FURG/AVAPolos/wiki/Manual-de-Utiliza%C3%A7%C3%A3o) da ferramenta AVAPolos. 

## Realizando uma clonagem do AVAPolos na IES 

O procedimento de clonagem é semelhante ao procedimento de instalação. A diferença entre estes procedimentos é que uma instalação configura e adiciona os serviços do AVAPolos, enquanto uma clonagem realiza o processo de instalação com o adicional de mover toda a personalização realizada no moodle (cursos e usuários, por exemplo).

Para realizar o procedimento, acesse os aplicativos do sistema, conforme a figura abaixo.

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/aa763fc33d9ae52349ffe7dca045188c/figura11.png)

Em seguida, pesquise por AVAPolos e selecione a aplicação. Uma tela semelhante a figura será mostrada.

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/5bfaa8dace62871fe0437ac70a3dd597/figura222.png)

Basta selecionar "Exportar Instalador + Dados" e clicar em executar, conforme destacado na figura.

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/4e1300a6ec5a3f7af5c28b5a34c6950a/figura333.png)

Em seguida uma janela será aberta, nela é requisitada a senha de administrador.

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/dc5c5741bc929958a6f4c607039bd4fa/admin.png)

Ao finalizar será aberto um navegador de arquivos exibindo o arquivo de clonagem (destacado na imagem abaixo). 

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/4727f703b6746c74c2741d713a90c490/polo.png)

Este arquivo deve ser levado até o ambiente onde deseja-se instalar a clonagem   



## Instalando a clonagem no POLO 

Esta seção contém os procedimentos necessários para realizar o procedimento de instalação de uma clonagem do AVAPolos.  Para evitar quaisquer transtornos futuros, siga atentamente os passos aqui descritos.

Acesse o diretório/mídia removível onde encontra-se o arquivo de clonagem (instaladoravapolosPOLO) e execute os comandos (pode ser necessário inserir a senha de administrador).
 ```
 sudo bash instaladoravapolosPOLO
```
Em seguida o instalador perguntará se deseja prosseguir com a instalação. Digite "sim" para prosseguir e "nao" para cancelar a instalação. 

![installl](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/fd87fa55ee62af38b98e6296e56b0739/installl.png)

Após o fim da instalação, a solução AVAPolos pode ser acessada através do endereço.

```
 http://menu.avapolos/
```

## Desinstalar AVAPolos 

Esta seção contém os procedimentos necessários para desinstalação da solução AVAPolos. 

Acesse os aplicativos do sistema conforme a figura.

![figura11](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/aa763fc33d9ae52349ffe7dca045188c/figura11.png)

Digite AVA-Polos e selecione a aplicação.

Selecione a opção "Desinstalar o AVAPolos existente", conforme a figura .

![figura7](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/c4bd26c1a5fb1d01f89906794d12920b/figura7.png)

Ao clicar em executar um terminal será aberto. Insira a senha de administrador conforme mostrado na Figura 7.

![figura8](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/2f6430d7630b79f46f3096919d468406/figura8.png)

Aguarde alguns minutos, e a desinstalação será concluída.



