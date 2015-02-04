= Resolução de problemas =

== Mensagens de erro e/ou problemas durante a instalação do sistema ==

# Forbidden / You don't have permission to access /proethos on this server.
#* Verifique a configuração de Virtual Host da instância.
# Not Found - The requested URL /proethos/ was not found on this server.
#* Verifique a estrutura de diretórios indicada em ''DocumentRoot'' no Virtual Host da instância.
# erro-setup1.jpg (http://localhost/proethos/_install/)
#* Usuário ''sa_proethos'' inexistente no ''MySQL'' e/ou senha incorreta. Pode também ter sido criado o usuário mas este não foi 

associado à base de dados ''proethos''.
# erro-setup2.jpg (http://localhost/proethos/_install/)
#* Altere a variável ''short_open_tag'' para 'On' no arquivo php.ini.
#** short_open_tag = On

== Mensagens de erro e/ou problemas com acesso ao sistema ==

# Esta página não está disponível / Esta página não pode ser exibida
#* Verifique se:
#** o servidor web está online e o serviço web foi iniciado normalmente;
#** o domínio está registrado em um servidor de DNS;
#** utilizando as ferramentas ping e traceroute, há problemas com a comunicação de seu equipamento com a web.
# 