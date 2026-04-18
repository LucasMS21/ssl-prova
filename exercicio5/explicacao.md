# Exercício 5 – Certificado

Neste exercício foi gerado um certificado digital autoassinado com validade de 365 dias.

Comando utilizado:
- sudo openssl x509 -req -days 365 -in aluno.csr -signkey aluno.key -out aluno.crt

O certificado foi criado a partir do CSR e assinado com a própria chave privada, caracterizando um certificado autoassinado.

Esse tipo de certificado é útil em ambientes de teste e laboratório, embora normalmente não seja reconhecido como confiável pelos navegadores sem configuração adicional.
