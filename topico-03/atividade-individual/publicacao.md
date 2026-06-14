# Publicação do site

## Nível escolhido
Nível 2 - Intermédio

## Rota escolhida
Nginx

## Ficheiros criados
- `index.html` — página inicial do serviço
- `sobre.html` — página com informação sobre o projeto
- `style.css` — folha de estilos partilhada pelas duas páginas

## Local de publicação
```
/var/www/html/topico-03/
```

## Comandos principais utilizados

### Instalação do Nginx
```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

### Criação da pasta de publicação
```bash
sudo mkdir -p /var/www/html/topico-03/
```

### Cópia dos ficheiros
```bash
sudo cp -r topico-03/atividade-individual/site/* /var/www/html/topico-03/
```

### Permissões
```bash
sudo chown -R www-data:www-data /var/www/html/topico-03/
sudo chmod -R 755 /var/www/html/topico-03/
```

### Verificação dos ficheiros publicados
```bash
ls -l /var/www/html/topico-03/
```

### Verificação do estado do Nginx
```bash
sudo systemctl status nginx
```

## Resultado obtido

O site foi criado com sucesso e validado com navegador e `curl`.

URLs testados:
- `http://localhost/topico-03/` → página inicial
- `http://localhost/topico-03/sobre.html` → página sobre

A navegação entre as duas páginas funciona corretamente. A folha de estilos CSS foi aplicada em ambas as páginas.

## Limitações encontradas
- Foi tentada a publicação com Nginx na VM Kali Linux, mas o serviço falhou devido a um erro de configuração em `/etc/nginx/sites-enabled/default:40`.
- A configuração de HTTPS (TLS/SSL) não foi realizada neste tópico — será abordada no Tópico 4.
