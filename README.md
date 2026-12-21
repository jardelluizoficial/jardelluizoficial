<img src="https://raw.githubusercontent.com/jardelluizoficial/jardelluizoficial/5f4c998a1926bcd01101e484a278ba9d651b5153/assets/editorial-banner.svg" width="100%" alt="Jardel Luiz | Cloud &amp; DevOps">

Estudo **Cloud e DevOps** na prática. Nos meus laboratórios, configuro servidores Linux, testo serviços da AWS e aprendo a rodar aplicações com Docker.

Gosto de provocar falhas de propósito e investigar o que aconteceu. Aqui compartilho os comandos, os diagramas e o raciocínio por trás dos testes, pensando em quem está começando.

Curso Computação em Nuvem na Anhanguera e participo do AWS re/Start pela Escola da Nuvem.

## Deu 404. O servidor caiu?

No meu laboratório com **Amazon EC2**, tentei abrir um arquivo que eu sabia que não existia. Depois, pedi a página que publiquei no mesmo servidor, pela mesma porta.

```text
GET /ausente.html    →    404 Not Found
GET /index.html      →    200 OK
```

Nesse caso, **o próprio servidor me devolveu o 404**. Eu já sabia que a conexão funcionava. Bastou trocar o caminho do arquivo para receber a página, sem mexer no firewall.

E quando o serviço para de verdade? [Fiz esse teste no Ubuntu](https://github.com/jardelluizoficial/sistemas-operacionais/tree/main/Linux/projeto-1-servico-web/#falha). Dessa vez, o `curl` nem conseguiu se conectar.

[**Ver o teste na AWS**](https://github.com/jardelluizoficial/projetos-cloud/tree/main/AWS/ec2/) · [Script de inicialização em Bash](https://github.com/jardelluizoficial/projetos-cloud/blob/main/AWS/ec2/iniciar.sh) · [Automação em Python](https://github.com/jardelluizoficial/projetos-cloud/blob/main/AWS/labs.py)

## Outros testes que documentei

| Laboratório | Pergunta que guiou o teste |
| --- | --- |
| [Amazon S3](https://github.com/jardelluizoficial/projetos-cloud/tree/main/AWS/s3/) | Como conferir se o arquivo que recuperei do backup é idêntico ao original? |
| [DNS no Windows](https://github.com/jardelluizoficial/sistemas-operacionais/tree/main/Windows/laboratorios-de-redes/diagnostico-dns/) | Por que o `ping` funciona com o IP, mas falha com o nome do servidor? |
| [NAT no Packet Tracer](https://github.com/jardelluizoficial/redes-de-computadores/tree/main/nat-roteador-sem-fio/) | Qual endereço IP o servidor vê quando meu computador passa pelo roteador? |
| [Active Directory](https://github.com/jardelluizoficial/sistemas-operacionais/tree/main/Windows/active-directory/) | Por que a unidade de rede sumiu se a pasta continua acessível? |

[**Todos os repositórios**](https://github.com/jardelluizoficial?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/jardelluizcloud/)
