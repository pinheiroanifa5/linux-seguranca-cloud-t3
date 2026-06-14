# Validação

## URLs testados
| Página          | URL                                          |
|-----------------|----------------------------------------------|
| Página inicial  | `http://localhost/topico-03/`                |
| Página "sobre"  | `http://localhost/topico-03/sobre.html`      |

## Forma de validação
- Navegador (acesso direto ao URL)
- `curl` na linha de comandos

## Resultado dos testes

### Teste com curl — página inicial
```bash
curl -I http://localhost/topico-03/
```
Resultado obtido: **HTTP 200 OK**

### Teste com curl — página sobre
```bash
curl -I http://localhost/topico-03/sobre.html
```
Resultado obtido: **HTTP 200 OK**

### Verificação do estado do serviço Nginx
```bash
sudo systemctl status nginx
```

## Evidências

Ficheiros guardados na pasta `evidencias/`:

| Ficheiro | Descrição | Estado |
|----------|-----------|--------|
| `browser-index.png` | Print da página inicial no navegador | ✅ |
| `browser-sobre.png` | Print da página sobre no navegador | ✅ |

## Observações
- A CSS foi confirmada visualmente no navegador (cores, tipografia e layout aplicados).
- A ligação entre `index.html` e `sobre.html` funciona nos dois sentidos.
- A publicação com Nginx na VM Kali Linux encontrou dificuldades de configuração, documentadas em `publicacao.md`.
