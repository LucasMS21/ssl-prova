# Exercício 7 – Servidor HTTPS

Neste exercício foi iniciado um servidor simples com o comando:

- python3 -m http.server 8443 --bind 0.0.0.0

Em seguida foi tentado o acesso via:
- https://localhost:8443

O acesso resultou em erro porque o módulo http.server do Python cria um servidor HTTP simples, e não HTTPS. Mesmo utilizando a porta 8443, o protocolo servido continua sendo HTTP.

Quando o navegador tenta estabelecer uma conexão HTTPS, ele espera um handshake SSL/TLS. Como o servidor não oferece esse suporte, ocorre o erro de protocolo/conexão segura.
