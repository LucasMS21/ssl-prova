# Exercício 4 – CSR

Neste exercício foi criado um CSR (Certificate Signing Request) a partir da chave privada gerada anteriormente.

Comando utilizado:
- sudo openssl req -new -key aluno.key -out aluno.csr

O CSR é uma solicitação de assinatura de certificado. Ele reúne informações de identificação do proprietário e a chave pública correspondente, sendo utilizado para gerar ou solicitar um certificado digital.

Durante a execução do comando, foram preenchidos os dados de identificação solicitados pelo OpenSSL.
