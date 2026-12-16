# Desafio-Simulando-um-ataque-de-brute-force-de-senhas-com-medusa-e-kali


*Configuração de ambiente virtualizado para testes de segurança e pentest*

Foi realizada a instalação e configuração de duas máquinas virtuais (VMs) no Oracle VM VirtualBox: uma com o sistema operacional **Kali Linux** e outra com o **Metasploitable 2**. 

Para possibilitar a comunicação entre os ambientes, foi configurada uma rede virtual do tipo **Host-Only Adapter**, permitindo a conectividade entre as máquinas virtuais em um ambiente isolado da rede externa, destinado à realização de práticas de segurança da informação e testes em laboratório.
<img width="1100" height="836" alt="{FEA6BA85-0187-4DF2-82EC-CA087B1D74B6}" src="https://github.com/user-attachments/assets/79e4a658-adef-4c6b-a772-2fbf1971dd51" />


Kali Linux 

<img width="1277" height="1033" alt="{26A20E97-FE76-4D0F-94AF-206DBC9528A0}" src="https://github.com/user-attachments/assets/8211eba4-6732-4e09-bf1b-c79af15f6106" />


Metasploitable 2 

<img width="719" height="472" alt="{4CBA659D-CC92-4F19-AB99-D4C3387762AE}" src="https://github.com/user-attachments/assets/52cdd3ac-d0b8-4760-a1e8-c1886b063bc8" />


*Ataque de força bruta ao serviço FTP utilizando Medusa*

Para a realização do teste de força bruta contra o **serviço FTP**, inicialmente foram elaboradas listas de usuários e senhas com credenciais comumente utilizadas (*wordlists*). Em seguida, foi utilizada a ferramenta **Medusa** para executar tentativas automatizadas de autenticação, testando diferentes combinações de usuários e senhas com o objetivo de identificar credenciais válidas na máquina de testes (Metasploitable 2).


<img width="1279" height="1030" alt="{B41B936F-3E09-4150-A023-20D7872EC13E}" src="https://github.com/user-attachments/assets/798586f8-b68d-4bf0-9a3f-2fb5d6d78a79" />


<img width="383" height="190" alt="{D6338403-98D0-4259-B981-802CDD905D83}" src="https://github.com/user-attachments/assets/c471d7ba-de8f-4b69-a618-af278da5613b" />


*Ataque de força bruta em formulário de login web utilizando DVWA*

Foi realizado um teste de força bruta (*Brute Force Attack*) contra o formulário de autenticação web da aplicação **Damn Vulnerable Web Application (DVWA)**. O objetivo foi avaliar a segurança do mecanismo de autenticação por meio de tentativas automatizadas de login, utilizando combinações de usuários e senhas previamente definidas em listas (*wordlists*), a fim de identificar credenciais válidas e analisar possíveis vulnerabilidades no processo de autenticação. 


<img width="1281" height="1031" alt="{EFD34408-3F1E-4A00-B679-5953710B1B8F}" src="https://github.com/user-attachments/assets/09b5626e-eea8-4559-baab-3089f6a36972" />


Inicialmente, foram criadas listas de usuários e senhas (*wordlists*) contendo combinações de credenciais para utilização na ferramenta **Medusa**. Essas listas foram utilizadas como base para a execução de tentativas automatizadas de autenticação no formulário de login web da aplicação **DVWA (Damn Vulnerable Web Application)**, com o objetivo de identificar credenciais válidas e avaliar a resistência do mecanismo de autenticação contra ataques de força bruta.


<img width="1277" height="1025" alt="{F55031F6-7A0C-4929-890E-9456EFA5E88F}" src="https://github.com/user-attachments/assets/94a87012-4f2d-43d5-bbfa-abef746946f3" />


<img width="1284" height="1028" alt="{8EF8622C-07AD-47C1-A5D9-6C8E65E7BCF8}" src="https://github.com/user-attachments/assets/d9c1d041-59ab-4686-ae0a-67e827b1c4de" />


*Enumeração SMB e Password Spraying com validação de acesso via smbclient*

Foi realizado um teste de **Password Spraying** contra o serviço **SMB (Server Message Block)**, simulando um cenário corporativo com configurações inadequadas de segurança. Inicialmente, foi realizada a **enumeração SMB**, com o objetivo de identificar informações sobre usuários, compartilhamentos de rede e recursos disponibilizados pelo serviço.

Em seguida, foram executadas tentativas de autenticação utilizando a técnica de **Password Spraying**, na qual uma senha previamente definida é testada contra diferentes contas de usuário. Após a identificação de possíveis credenciais válidas, foi utilizada a ferramenta **smbclient** para validar a autenticação e verificar o acesso aos compartilhamentos de rede, simulando uma possível cadeia de exploração em um ambiente corporativo.


<img width="1274" height="1026" alt="{E3CE133F-34CB-44C5-A833-E4839D0F3426}" src="https://github.com/user-attachments/assets/084287b0-71bc-4059-9cc5-1b009b4facc6" />

<img width="1277" height="1023" alt="{BF6E66CF-F4C4-448A-859E-A40685CAB49B}" src="https://github.com/user-attachments/assets/e855f37b-6d6e-4a59-8cbe-d382cb4433fb" />

<img width="1278" height="1029" alt="{A4DCD0BB-834B-43E6-95B7-30B7F2BE22C3}" src="https://github.com/user-attachments/assets/2f77b1f3-99a1-4ba9-863c-d57be639ad1a" />

<img width="1282" height="677" alt="{42A4BC36-A1A1-4B2D-842C-4ABF8336A31E}" src="https://github.com/user-attachments/assets/db63a89a-7e57-4fd1-80a4-ce5ec0eaaa60" />


Com a conclusão dessas atividades, o desafio proposto foi finalizado com sucesso, proporcionando uma experiência prática e enriquecedora na área de Segurança da Informação. Durante os testes, foram exploradas técnicas de reconhecimento, enumeração, força bruta, Password Spraying e validação de credenciais, além da utilização de ferramentas como Kali Linux, Medusa e smbclient.

A experiência contribuiu para o aprofundamento dos conhecimentos em **Pentest, exploração de vulnerabilidades e avaliação de segurança em ambientes de rede e aplicações web**, reforçando a importância de identificar e mitigar falhas de configuração e autenticação.
