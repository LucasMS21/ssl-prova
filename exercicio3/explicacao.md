
# Exercício 3 – Geração da Chave Privada

Neste exercício foi gerada uma chave privada RSA de 2048 bits.

Comando utilizado:
- sudo openssl genrsa -out aluno.key 2048

A chave privada é um elemento fundamental da criptografia assimétrica. Ela deve ser mantida em sigilo e será usada posteriormente para criar o CSR e assinar o certificado digital.

O tamanho de 2048 bits é amplamente utilizado por oferecer um bom nível de segurança.