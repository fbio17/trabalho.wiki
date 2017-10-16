Resumo: Essa especificação trata do caso de uso “Gerenciar catálogo dos gatos”, onde o administrador pode adicionar, excluir ou editar as informações dos gatos do seu catálogo.
Tipo: Concreto 
Atores:

·	Primário: Administrador

# Fluxo Principal de Eventos:

P1. O administrador solicita acesso ao catálogo de gatos. (RNG001) 

P2. O sistema apresenta o catálogo ao administrador. 

P3. O administrador vai adicionar um gato ao catálogo. 

P4. O sistema apresenta o formulário de adição.

P5. O administrador preenche o formulário. (RNG002)

P6. O sistema avalia o formulário 

P7. O sistema aprova o formulário. (E1)

P8. O caso de uso encerra.

#Fluxos Alternativos:

# A1 Caso o administrador decida excluir um gato em P1:

A1.1. O sistema apresentará uma mensagem. (MSG001)

A1.2. O administrador preenche os dados do gato. 

A1.3. O sistema encerra.


# A2. Caso o administrador decida editar as informações dos gatos:

A2.1. O sistema apresentará uma mensagem. (MSG002)

A2.2. O administrador preenche as informações do gato que vai editar.

A2.3. O sistema apresenta uma mensagem. (MSG004)

A2.4. O sistema encerra.

# Fluxos de Exceção:

# E1. Caso o administrador adicione o mesmo gato ao catálogo em P5:

E1.1. O sistema envia uma mensagem ao administrador (MSG003).

E1.2. O sistema volta para P4.

# E2. Caso o sistema reprove a solicitação do administrador :

E2.1. O sistema envia uma notificação ao usuário (MSG004).

E2.2. O sistema encerra.
