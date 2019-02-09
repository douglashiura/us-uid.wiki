Versão 1.0.8

# Instalação o editor Sc3n410
* Requisitos: Tomcat 8.5 e Sistema Operacional Linux.
* Baixe o editor [us.war](https://github.com/douglashiura/us-uid/tree/master/files/us.war)
* Coloque o arquivo us.war na pasta ../tomcat/webapps/ (diretorio do tomcat)
* Reinicie o Tomcat
* Acesse pelo navegador o endereço http://localhost:8080/us (Se o tomcat estiver com a configuração padrão).
* Os US-UIDs são criados dentro da pasta ~/us-uid
![](https://github.com/douglashiura/us-uid/tree/master/files/Sc3n4r10.png)

# Instalação do plugin Scenario no Eclipse

Ir ao Menu:
Eclipse -> Help -> Install New Software

Add Repository

Name: Scenario

Location: http://agil.inf.ufsc.br/us/site-plugin/ ou http://localhost:8080/us/site-plugin/ 

Prosseguir com o processo normal de instalação do eclipse;

Obs.: é necessário reiniciar o eclipse.

<iframe width="560" height="315" src="https://www.youtube.com/embed/-XFAjRrK5F8" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

# Criar um projeto java e integrar com o repositório de Sc3n4r10
* Crie um projeto java
* Adicionar a biblioteca de dependência [us.jar](https://github.com/douglashiura/us-uid/tree/master/files/us.jar)
* Para utilizar os US-UIDs criados no editor Sc3n4r10:
* Alternativa A) crie o projeto no eclipse no diretório ~/us-uid (se estiver na mesma máquina que rode o Sc3n4r10).
* Alternativa B) copie e cole o diretório ~/us-uid no projeto que estiver programando.
* Alternativa C) Crie um projeto do git e clone no diretório ~/us-uid. O mesmo projeto do git pode ser clonado na ferramenta de edição de código (eclipse). 

## Abrir a visão dos testes e a visão do desenho do cenário
Eclipse -> Window -> Show View - Other -> Scenario -> (Scenario e Tests)
![](https://github.com/douglashiura/us-uid/tree/master/files/scenario_testes.png)

## Executar um arquivo *.us ou um pacote
* No Eclipse, clique com o botão direito do mouse no arquivo .us ou pacote ->  Run as -> Scenario




-------------------------------------------------------------------------------------------------------
Version 1.0.0

# Instalação o editor Sc3n410
* Requisitos: Tomcat 8 e Sistema Operacional Linux.
* Baixe o editor [us.war](https://github.com/douglashiura/us-uid/tree/master/files/us.war)
* Coloque o arquivo us.war na pasta ../tomcat/webapps/ (diretorio do tomcat)
* Reinicie o Tomcat
* Acesse pelo navegador o endereço http://localhost:8080/us (Se o tomcat estiver com a configuração padrão).
* Os US-UIDs são criados dentro da pasta ~/us-uid
![](https://github.com/douglashiura/us-uid/tree/master/files/Sc3n4r10.png)

# Instalação do plugin Scenario no Eclipse

Ir ao Menu:
Eclipse -> Help -> Install New Software

Add Repository

Name: Scenario

Location: http://agil.inf.ufsc.br/us/site-plugin/

Prosseguir com o processo normal de instalação do eclipse;

Obs.: é necessário reiniciar o eclipse.

# Criar um projeto java e integrar com o repositório de Sc3n4r10
* Crie um projeto java
* Adicionar a biblioteca de dependência [us.jar](https://github.com/douglashiura/us-uid/tree/master/files/us.jar)
* Para utilizar os US-UIDs criados no editor Sc3n4r10:
* Alternativa A) crie o projeto no eclipse no diretório ~/us-uid (se estiver na mesma máquina que rode o Sc3n4r10).
* Alternativa B) copie e cole o diretório ~/us-uid no projeto que estiver programando.
* Alternativa C) Crie um projeto do git e clone no diretório ~/us-uid. O mesmo projeto do git pode ser clonado na ferramenta de edição de código (eclipse). 

## Abrir a visão dos testes e a visão do desenho do cenário
Eclipse -> Window -> Show View - Other -> Scenario -> (Scenario e Tests)
![](https://github.com/douglashiura/us-uid/tree/master/files/scenario_testes.png)

## Executar um arquivo *.us ou um pacote
* No Eclipse, clique com o botão direito do mouse no arquivo .us ou pacote ->  Run as -> Scenario

