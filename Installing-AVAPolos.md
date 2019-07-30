### Install AVAPolos (IES) 

This section describes the procedures for installing the AVAPolos solution. To prevent any future issues, please follow the instruction of this page. If you are a developer, and want to customize the AVAPolos tool, access [customizing AVAPolos](https://github.com/C3FURG/AVAPolos/wiki/Customizing-AVAPolos).
You can download the tool, through web page http://avapolos.c3.furg.br/, or running the terminal command, 
```
 wget avapolos.c3.furg.br -O avapolos0.1beta.sh
```
Run the following to star the install procedure (you'll need root access)

```
sudo bash avapolos0.1beta.sh
```

Next, the installer will ask to proceed. Type "sim" to porceed and "nao" to cancel the installation.

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/fd87fa55ee62af38b98e6296e56b0739/installl.png)

After finishing, access the address:
```
 http://menu.avapolos/
```
The main menu shows the current services of AVAPolos solution. The standard services are, [eduCAPES](https://educapes.capes.gov.br/), [MediaWiki](https://www.mediawiki.org/wiki/MediaWiki), [Moodle](https://docs.moodle.org/all/pt_br/P%C3%A1gina_principal) and moodle [Downloads](http://downloads.avapolos/) for diverse operating systems.

You can access moodle through the main menu, detached below.

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/028b890587ac12e3a3be290eafa66772/acs1.png)

Next select the moodle tool

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/d9cbfa78b0c7a040793d1602867962f1/acs2.png)

The standard admin ID and password are:

```
 admin
 Admin@123
```
We strongly recommend to change the admin's password. Now you can access the services of AVAPolos solution. You have full access to administrative procedures of Moodle. 

To learn how to use AVAPolos solution access the [user manual](https://github.com/C3FURG/AVAPolos/wiki/User-Manual)  

## Cloning AVAPolos 

This procedure is similar to installing. The main difference is, the installation configures and add services to AVAPolos, while the cloning process installs AVAPolos and moves all previous added content by the IES admin, e.g users and courses.

To clone AVAPolos, acess the system apps (figure),

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/aa763fc33d9ae52349ffe7dca045188c/figura11.png)

Next, type "AVAPolos" and select the application. The screen will be shown.

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/5bfaa8dace62871fe0437ac70a3dd597/figura222.png)

Next, select "Exportar Instalador + Dados", then click "executar",

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/4e1300a6ec5a3f7af5c28b5a34c6950a/figura333.png)

A window will be prompted, requesting the admin's password.

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/dc5c5741bc929958a6f4c607039bd4fa/admin.png)

A file browser containing the cloning file will be shwon,

![](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/4727f703b6746c74c2741d713a90c490/polo.png)

This file should be moved to the environment where the cloning will be installed.
 
## Setup a cloning (POLO) 

This section describes the procedures for installing a AVAPolos cloning. To prevent any issues, follow the procedures in this section.

Access the directory/removable media where the cloning file (instaladoravapolosPOLO) is located, the run the following

 ```
 sudo bash instaladoravapolosPOLO
```
Next the isntaller will ask to proceed. Type "sim" to proceed installing and "nao" to stop abort the installer.

![installl](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/fd87fa55ee62af38b98e6296e56b0739/installl.png)

Next, you can access the AVAPolos solution through the web address,

```
 http://menu.avapolos/
```

## Uninstall AVAPolos 

This section describes the procedure to uninstall AVAPolos solution.

Access the system apps,


![figura11](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/aa763fc33d9ae52349ffe7dca045188c/figura11.png)

Type AVAPolos, then select the app.

Select "Desinstalar o AVAPolos existente".

![figura7](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/c4bd26c1a5fb1d01f89906794d12920b/figura7.png)

A terminal will be prompted, asking for admin's password.

![figura8](https://gitlab.c3.furg.br/c3furg/avapolos-source/wikis/uploads/2f6430d7630b79f46f3096919d468406/figura8.png)

After a few minutes, AVAPolos will be completely removed from your system.
Aguarde alguns minutos, e a desinstalação será concluída.



