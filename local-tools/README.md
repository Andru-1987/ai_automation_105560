i# Temario de N8N -> 
Gestionar creacion de instancia local de N8N usando docker.
![Link a n8n local community](https://github.com/n8n-io/n8n.git)

```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

