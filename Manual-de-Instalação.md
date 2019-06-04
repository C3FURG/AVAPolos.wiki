### Instalar AVAPolos na Instituição que oferece os cursos (IES) 

Esta seção contém os procedimentos necessários para realizar a instalação da solução AVAPolos. Para evitar quaisquer transtornos futuros, siga atentamente os passos aqui descritos. Se você seja desenvolvedor acesse a página de [customização da instalação](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/Customizando-a-Instala%C3%A7%C3%A3o)
Caso ainda não possua o arquivo de instalação, realize o download do instalador através do site http://avapolos.c3.furg.br/. Ou pelo comando em um terminal Linux,
```
 wget avapolos.c3.furg.br -O avapolos.sh
```

Execute os comandos abaixo para dar início ao processo de instalação (é necessáro ter privilégios de administrador do sistema Linux).
```
sudo chmod 744 avapolos.sh
sudo bash ./avapolos.sh
```

Em seguida o instalador perguntará se deseja prosseguir com a instalação. Digite "sim" para prosseguir e "nao" para cancelar a instalação.

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/fd87fa55ee62af38b98e6296e56b0739/installl.png)


Após alguns instantes, o instalador dará início as configurações de rede.

[[https://github.com/C3FURG/AVAPolos/blob/master/img/install2.png]]

[[https://github.com/C3FURG/AVAPolos/blob/master/img/install3.png]]

[[https://github.com/C3FURG/AVAPolos/blob/master/img/install4.png]]

[[https://github.com/C3FURG/AVAPolos/blob/master/img/install5.png]]

Ao finalizar, acesse no navegador o endereço:

 http://menu.avapolos/

Acesse o moodle através do menu circulado na imagem.

[[https://github.com/C3FURG/AVAPolos/blob/master/img/acs1.png]]

Em seguida selecione a ferramenta moodle 

[[https://github.com/C3FURG/AVAPolos/blob/master/img/acs2.png]]

A senha e login padrão de acesso como administrador são:

 admin
 Admin@123

É fortemente recomendável que a senha de administrador seja alterada. A partir da instalação é possível executar procedimentos administrativos do moodle, como por exemplo, incluir cursos e cadastrar usuários. 

Para obter instruções de utilização da ferramenta acesse [https://github.com/C3FURG/AVAPolos/wiki/Manual-de-Utiliza%C3%A7%C3%A3o o manual de utilização ] da ferramenta AVAPolos. 

=== Realizando uma clonagem do AVAPolos na IES ===

O procedimento de clonagem é semelhante ao procedimento de instalação. A diferença entre estes procedimentos é que uma instalação configura e adiciona os serviços do AVAPolos, enquanto uma clonagem realiza o processo de instalação com o adicional de mover toda a personalização realizada no moodle (cursos e usuários, por exemplo).

Para realizar o procedimento, acesse os aplicativos do sistema, conforme a Figura 1.

[[https://github.com/C3FURG/AVAPolos/blob/master/img/figura11.png]]

Em seguida, pesquise por AVA-Polos e selecione a aplicação. Uma tela semelhante a Figura 2 será mostrada.

[[https://github.com/C3FURG/AVAPolos/blob/master/img/figura222.png]]

Basta selecionar "Exportar Instalador + Dados" e clicar em executar, conforme destacado na Figura 3.

[[https://github.com/C3FURG/AVAPolos/blob/master/img/figura333.png]]

Ao finalizar será aberto um navegador de arquivos exibindo o arquivo de clonagem (destacado na imagem abaixo). 

[[https://github.com/C3FURG/AVAPolos/blob/master/img/installpolo.png]]

Este arquivo deve ser levado até o ambiente onde deseja-se instalar a clonagem   



=== Instalando a clonagem no POLO ===

Esta seção contém os procedimentos necessários para realizar o procedimento de instalação de uma clonagem do AVAPolos.  Para evitar quaisquer transtornos futuros, siga atentamente os passos aqui descritos.

Acesse o diretório/mídia removível onde encontra-se o arquivo de clonagem (AVAPolos_instalador_POLO) e execute os comandos (pode ser necessário inserir a senha de administrador).
 
 sudo chmod 744 AVAPolos_instalador_POLO
 sudo bash ./AVAPolos_instalador_POLO

Após alguns instantes, o instalador dará início as configurações de rede.

[[https://github.com/C3FURG/AVAPolos/blob/master/img/install2.png]]

[[https://github.com/C3FURG/AVAPolos/blob/master/img/install3.png]]

[[https://github.com/C3FURG/AVAPolos/blob/master/img/install4.png]]

[[https://github.com/C3FURG/AVAPolos/blob/master/img/install5.png]]

Após instalação no polo estará concluída.

=== Desinstalar AVAPolos ===

Esta seção contém os procedimentos necessários para desinstalação da solução AVAPolos. 

Acesse os aplicativos do sistema conforme a Figura 5.

[[https://github.com/C3FURG/AVAPolos/blob/master/img/figura11.png]]

Digite AVA-Polos e selecione a aplicação.

Selecione a opção "Desinstalar o AVAPolos existente", conforme a Figura 6.

[[https://github.com/C3FURG/AVAPolos/blob/master/img/figura7.png]]

Ao clicar em executar um terminal será aberto. Insira a senha de administrador conforme mostrado na Figura 7.

[[https://github.com/C3FURG/AVAPolos/blob/master/img/figura8.png]]

Aguarde alguns minutos, e a desinstalação será concluída.



