# Documentação do Sistema
- [Protótipos de Tela](https://github.com/fbio17/trabalho/wiki/prototipo)
- [Regras de negócio](https://github.com/fbio17/trabalho/wiki/Regras-de-neg%C3%B3cio)
- [Mensagens do sistema](https://github.com/fbio17/trabalho/wiki/Mensagens-do-sistem)
- [Descrição dos requisitos não funcionais](https://github.com/fbio17/trabalho/wiki/Descri%C3%A7%C3%A3o-dos-requisitos-n%C3%A3o-funcionais) 
- [Diagrama de atividade](https://github.com/fbio17/trabalho/wiki/Diagrama-de-atividades)


Resumo: Essa especificação trata do caso de uso “Gerenciar catálogo dos gatos”, onde o administrador pode adicionar, excluir ou editar as informações dos gatos presentes no catálogo.

Tipo: Concreto 

Atores:

·	Primário: Administrador

Fluxo Principal de Eventos:

P1. O administrador solicita acesso ao catálogo de gatos. 

P2. O sistema apresenta o catálogo ao administrador. (RNG001)

P3. O administrador vai adicionar um gato ao catálogo. 

P4. O sistema apresenta o formulário de adição. [RNG002](https://github.com/fbio17/trabalho/wiki/Regras-de-neg%C3%B3cio)

P5. O administrador preenche o formulário. 

P6. O sistema avalia o formulário. (RNG003, RNG004)(E1) 

P7. O sistema aprova o cadastro.

P8. O caso de uso encerra.


Fluxos Alternativos:

A1. Caso o administrador decida excluir um gato:

A1.1 Em P2 o sistema verifica que o administrador decide excluir um gato do catálogo.

A1.2. O sistema apresentará uma mensagem. (MSG001)

A1.3. O sistema apresenta as fotos dos gatos no catálogo. 

A1.4. O administrador escolhe o gato e o exclui.

A1.5 O caso de uso encerra.


A2. Caso o administrador decida editar as informações dos gatos:

A2.1. Em P2, o sistema verifica que o administrador quer editar as informações de um gato.

A2.2. O sistema apresentará uma mensagem. (MSG002)

A2.3. O sistema apresenta o catálogo com os gatos.

A2.4. O administrador escolhe um gato e edita suas informações.

A2.5. O sistema apresenta uma mensagem. 

A2.6. O caso de uso encerra.


Fluxos de Exceção:

E1. Caso o administrador adicione informações inválidas:

E1.1. Em P6 o sistema verificou que o administrador adicionou informações inválidas no formulário de adição de gatos.

E1.2. O sistema envia uma mensagem ao administrador. (MSG003)

E1.3. O caso de uso encerra.


E2. Caso o administrador adicione informações que já foram adicionadas:

E2.1. Em P6 o sistema verificou que o administrador adicionou informações que já foram adicionadas.

E2.2. O sistema envia uma mensagem ao administrador. (MSG004)

E2.3. O caso de uso encerra.



