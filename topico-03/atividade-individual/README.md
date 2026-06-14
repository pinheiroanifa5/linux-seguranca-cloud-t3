# Atividade prática individual - Tópico 3

## Nível realizado
Nível 2 - Intermédio

## Objetivo
Criar e publicar um pequeno serviço web estático (HTML + CSS) num servidor Linux
utilizando Nginx, validar o acesso e documentar todo o processo.

## Ambiente utilizado
VM Kali Linux (VirtualBox)

## Rota de publicação
Nginx

## Ficheiros criados

```
atividade-individual/
├── site/
│   ├── index.html
│   ├── sobre.html
│   ├── style.css
│   └── logo.svg
├── evidencias/
├── comandos.txt
├── publicacao.md
├── validacao.md
├── Relatorio_Topico03.docx
└── README.md
```

## URLs testados
- `http://localhost/topico-03/` — página inicial
- `http://localhost/topico-03/sobre.html` — página sobre

## Evidências produzidas
- `evidencias/browser-index.png` — página inicial no navegador
- `evidencias/browser-sobre.png` — página sobre no navegador

## Dificuldades encontradas
- Foi tentada a publicação com Nginx na VM Kali Linux, mas o serviço não arrancou devido a um erro de configuração no ficheiro `/etc/nginx/sites-enabled/default`.
- A configuração HTTPS ficou fora do âmbito deste tópico e será tratada no Tópico 4.

## Link do repositório GitHub
https://github.com/pinheiroanifa5/linux-seguranca-cloud-t3

## Próximos passos
No **Tópico 4** serão abordadas as seguintes melhorias de segurança:
- Configurar HTTPS com certificado TLS
- Configurar firewall (UFW)
- Ativar e analisar logs de acesso do Nginx
- Aplicar cabeçalhos de segurança HTTP (HSTS, X-Frame-Options, CSP)
- Rever permissões de ficheiros e hardening do servidor
