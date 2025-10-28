# README.md
Configuração básica de Ataque em campo controlado no Metasploitable 2 e uso da Medusa para ataques brute force


1 - MÁQUINAS INSTALADAS METASPLOITABLE E KALI LINUX
2 - VERIFICAÇÃO DE CONEXÃO ENTRE NO QUAL OBTEVE SUCESSO
<div align="center">
  <img width="648" height="517" alt="Image" src="https://github.com/user-attachments/assets/291556fc-b7e0-49b8-9e5a-c66b09bfbd7b" />
</div>

3- USANDO O NMAP PARA FAZER UM SCAN NAS PORTAS 21,22,80,445,139.
**VERIFICANDO QUE TODAS ESTÃO ABERTAS.
UM ADENDO QUE A PORTA FTP É NECESSÁRIA QUE ESTEJA FECHADA, DEVIDO A ELA SER RESPONSÁVEL PELO COMPARTILHAMENTO DE ARQUIVOS ENTRE SERVIDOR E CLIENTE.
<div align="center">
 <img width="651" height="515" alt="Image" src="https://github.com/user-attachments/assets/7f5bf15b-a016-429d-a6eb-36d64d0e895f" />
</div>

4 - CONFIRMANDO QUE O FTP ESTÁ ATIVO
**DETECTADO A ENTRADA, MAS AINDA NÃO SE TEM O LOGIN
<div align="center">
 <img width="646" height="511" alt="Image" src="https://github.com/user-attachments/assets/7e0b9ab4-7604-4def-a315-ea451d69cb89" />
</div>

5 - CRIANDO AS LISTA E USANDO A MEDUSA PARA O ATAQUE DE FORÇA
**LISTAS CRIADAS VIA TERMINAL
<div align="center">
 <img width="612" height="229" alt="Image" src="https://github.com/user-attachments/assets/85d77557-2909-48e1-a331-425eac75df76" />
</div>

**RESULTADO (passlog.txt e usuario.txt)
<div align="center">
 <img width="655" height="473" alt="Image" src="https://github.com/user-attachments/assets/2e14dcf6-fa22-4c92-b10c-4b6c9e7bffbe" />
</div>

6 - UTILIZAÇÃO DA MEDUSA PARA O ATAQUE BRUTE FORCE COM OS ARQUIVOS DE LOGIN E SENHA CRIADOS.
**HOUVE UMA TENTATIVA COM SUCESSO DURANTE A EXECUÇÃO NO METASPLOITABLE 2 (SERVIDOR)
<div align="center">
 <img width="651" height="512" alt="Image" src="https://github.com/user-attachments/assets/75929bfa-6a53-4f08-a7fd-4ca74b5c7cc3" />
</div>

7 - VALIDANDO O ACESSO MANUAL NOVAMENTE
**LOGIN REALIZADO COM SUCESSO!!!!
<div align="center">
 <img width="673" height="511" alt="Image" src="https://github.com/user-attachments/assets/2230d17d-5ff3-49a5-8d4c-b2aff8f60c79" />
</div>

8 - COMO SE PROTEGER NESTE CASO?
*UTILIZAR SENHAS FORTES, LONGAS E IMPREVISÍVEIS E ALTERADAS AO LONGO DO TEMPO.
*USAR AUTENTICAÇÃO MULTIFATOR.
*AUDITORIAS PERIÓDICAS.

9 - ATAQUES DE FORÇA BRUTA A FORMULÁRIOS DE LOGIN NO DVWA
**ENTRANDO NO FORMULÁRIO ONLINE E FAZENDO A VERIFICAÇÃO DO LOGIN, OLHANDO A REQUISIÇÃO QUE FOI FALHA, DESSE JEITO O MEDUSA IRÁ FAZER UMA ANÁLISE PARA IDENTIFICAR E ENCONTRAR O LOGIN CORRETO.
<div align="center">
 <img width="1169" height="689" alt="Image" src="https://github.com/user-attachments/assets/59c31e64-d0a6-4b84-afdf-089540384d0f" />
</div>

10 - SERÁ UTILIZADO AS MESMAS LISTAS PARA TESTE
**HOUVERAM ALGUNS ERROS PARA ACESSAR, DEVIDO A ISSO O ATAQUE BRUTE FORCE NÃO FOI BEM SUCEDIDO, POIS A FERRAMENTA MEDUSA NÃO FUNCIONOU, DANDO SUCESSO PARA TODOS. 
<div align="center">
 <img width="1275" height="708" alt="Image" src="https://github.com/user-attachments/assets/73a97ab0-50f9-4d55-9dba-23b765268917" />
</div>

11 - ATAQUE EM CADEIA + ENUMERAÇÃO SMB (SERVER MESSAGE BLOCK) E SPRAYING 
SIMULANDO ATAQUE A REDE INTERNA POR COM SENHA DESCOBERTA POR PHISHING
USANDO O ENUM4 PARA LISTAR USUARIOS


<div align="center">
 <img width="529" height="444" alt="Image" src="https://github.com/user-attachments/assets/e123758a-7614-4565-98a9-c7b176b2b9bb" />
</div>
12 - ALVOS ENCONTRADOS

<div align="center">
 <img width="451" height="707" alt="Image" src="https://github.com/user-attachments/assets/f9fb400d-f8a4-463d-8337-6f38a29cd33e" />
</div>
13 - CRIANDO WORDLISTS DOS USUÁRIOS


<div align="center">
 <img width="668" height="174" alt="Image" src="https://github.com/user-attachments/assets/146b62d3-4256-4ff0-9ba0-4f5e76c44331" />
</div>
14 - REALIZANDO ATAQUE COM MEDUSA.
**TENTATIVA E SUCESSO - Acess Allowed
<div align="center">
 <img width="1275" height="694" alt="Image" src="https://github.com/user-attachments/assets/2c87e74a-7c18-4420-829d-7505918d802f" />
</div>
15 - VERIFICANDO ACESSO COMO ADMIN USANDO O USERNAME
**HÁ UM WORKGROUP COM MEU NOME DEVIDO A TER EFETUADO UM GRUPO ANTERIORMENTE, PORÉM A MÁQUINA É DO METASPLOITABLE.
<div align="center">
 <img width="818" height="431" alt="Image" src="https://github.com/user-attachments/assets/42b56189-3e59-4b85-9b80-23e444a0f9ee" />
</div>



