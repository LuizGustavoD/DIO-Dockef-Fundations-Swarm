# Docker Swarm - Explicacao Simples do Lab

## O que aconteceu neste projeto

Este projeto usa **Vagrant + VirtualBox** para criar um pequeno cluster com 5 VMs:

- `master` (`10.10.10.100`)
- `node01` (`10.10.10.101`)
- `node02` (`10.10.10.102`)
- `node03` (`10.10.10.103`)
- `node04` (`10.10.10.104`)

Durante o `vagrant up`, aconteceu este fluxo:

1. Todas as maquinas executaram o `docker.sh`:
	- Instala Docker.
	- Instala Docker Compose.
	- Adiciona o usuario `vagrant` ao grupo `docker`.

2. A maquina `master` executou o `master.sh`:
	- Rodou `docker swarm init --advertise-addr=10.10.10.100`.
	- Isso transformou o `master` em **manager** do cluster.
	- Depois gerou o comando de entrada dos workers e salvou em `/vagrant/worker.sh`.

3. As maquinas `node01` a `node04` executaram o `worker.sh`:
	- Rodaram `docker swarm join --token ... 10.10.10.100:2377`.
	- Entraram no cluster como **workers**.

Resultado final: um swarm com 1 manager e 4 workers prontos para receber servicos em cluster.

## Docker Swarm em linguagem simples

Pense no Swarm como uma equipe:

- **Manager** = lider da equipe (decide onde cada tarefa vai rodar).
- **Workers** = executores (rodam os containers de fato).

Voce diz ao Swarm o estado desejado, por exemplo:

- "Quero 3 replicas da aplicacao X"

O Swarm cuida de:

- Distribuir essas replicas entre os nos.
- Recriar container se um falhar.
- Manter a quantidade desejada de replicas.
- Facilitar escala e alta disponibilidade.

Em resumo: com Docker Swarm voce para de gerenciar container por container e passa a gerenciar o **servico** como um todo.

## Comandos uteis para validar

No manager (`master`):

```bash
docker node ls
docker service ls
docker service create --name web --replicas 3 -p 80:80 nginx
docker service ps web
```

Se `docker node ls` mostrar os 5 nos, o cluster foi criado com sucesso.


### Aluno: Luiz Gustavo Dacome Damas
