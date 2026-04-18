# Exercício 8 – Validação

Neste exercício foi realizada a verificação do comportamento do navegador ao acessar o servidor configurado no exercício anterior.

A validação de um certificado no navegador depende de uma conexão HTTPS real, em que o servidor apresenta um certificado durante o handshake TLS.

Como o servidor iniciado com python3 -m http.server não oferece HTTPS nativamente, não foi possível realizar uma validação completa do certificado como ocorreria em um servidor HTTPS real.

Além disso, certificados autoassinados normalmente geram avisos de segurança no navegador, pois não foram emitidos por uma autoridade certificadora reconhecida.
