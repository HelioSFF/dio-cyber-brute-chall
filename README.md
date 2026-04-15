# dio-cyber-brute-chall
Desafio da DIO de cyber

Com 2 VMs (Kali e o Metasplotable 2) tive que utilizar o medusa e o enum4linux para poder ter acesso a maquina Metasplotable (ambas configuradas em host-only)
lá precisamos utilizar o medusa para fazer wordlist que continha simples combinações de possiveis usuarios e senhas para ter acesso a maquina/serviço ( primeiro FTP depois HTTP para descobrir a senha do DVWA e SMB para enumeração de usuarios)

<img width="523" height="38" alt="image" src="https://github.com/user-attachments/assets/4d603777-f633-4426-bbd0-dd5572a6f4f5" /> exemplo do FTP


<img width="1276" height="127" alt="image" src="https://github.com/user-attachments/assets/ca52887f-1206-4978-b40a-52c5a900787d" />
exemplo de um dos comandos utilizados na parte do HTTP

<img width="1241" height="36" alt="image" src="https://github.com/user-attachments/assets/c1c9e648-a075-4289-8471-6404e05918d3" />
e o resultado contendo o usuario e a senha do DVWA

no SMB foi parecido , precisei utilizar o medusa para encontrar a senhas do usuarios encontrados 
<img width="900" height="59" alt="image" src="https://github.com/user-attachments/assets/92903379-791f-4572-ac86-948bcd308e07" />

para depois poder conseguir encontrar no msfadmin

<img width="757" height="390" alt="image" src="https://github.com/user-attachments/assets/a8613d85-dfa6-4b2b-8127-ffc5b57e5fa7" />

