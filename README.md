1. Resumo do Projeto
Simulação de testes de autenticação fraca em rede isolada no VirtualBox (Kali Linux e Metasploitable 2 / DVWA), abordando força bruta clássica, password spraying (poucas senhas em vários usuários) e enumeração prévia de serviços, com foco em detecção e prevenção.

2. Cenários Documentados
FTP (porta 21): teste de credenciais fracas com medusa (-M ftp) e wordlists simples de usuário/senha.

Web / DVWA: automação de tentativas de login com medusa (-M http) apontando formulário e mensagem de falha em ambiente didático.

SMB (porta 445): password spraying com medusa (-M smbnt) usando senha comum contra lista de usuários enumerados.

3. Principais Mitigações
Senhas e MFA: exigir senhas fortes, bloquear senhas padrão e ativar autenticação multifator (MFA).

Controle de tentativas e rede: aplicar rate limiting/bloqueio progressivo, restringir exposição de portas/serviços e desativar protocolos inseguros quando possível.

Monitoramento: acompanhar falhas repetidas de autenticação e padrões distribuídos por várias contas nos logs.
