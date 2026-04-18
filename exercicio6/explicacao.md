# Exercício 6 – SCP

Neste exercício foi utilizado o comando scp para transferir o certificado digital para outro destino de forma segura.

Comando utilizado:
- scp aluno.crt usuario@IP_DESTINO:/etc/ssl/certificates/

O SCP (Secure Copy Protocol) permite copiar arquivos entre máquinas utilizando SSH, garantindo confidencialidade durante a transferência.

Neste caso, o arquivo enviado foi o certificado aluno.crt. A transferência depende da existência de conectividade com o destino, usuário válido e serviço SSH ativo na máquina remota.

Durante o teste, a transferência não foi concluída devido à indisponibilidade/configuração do destino, porém o comando e sua finalidade foram demonstrados corretamente.
