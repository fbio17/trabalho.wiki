**Resumo**: Essa especificação trata do caso de uso “Gerenciar catálogo dos gatos”, onde o administrador pode adicionar, excluir ou editar as informações dos gatos presentes no catálogo.

**Tipo**: Concreto

**Atores**:

* Primário: Usuário

## Fluxo Principal de Eventos:

P1. O administrador solicita acesso ao catálogo de gatos. ([IV001](https://github.com/fbio17/trabalho/wiki/Prototipos#iv001))

P2. O sistema apresenta o catálogo ao administrador. ([RNG001](https://github.com/fbio17/trabalho/wiki/Regras-de-neg%C3%B3cio#rng001), [A3](https://github.com/fbio17/trabalho/wiki/CdU001---Especifica%C3%A7%C3%A3o-Do-Caso-de-Uso#a3-caso-o-administrador-decida-buscar-o-gato), [IV002](https://github.com/fbio17/trabalho/wiki/Prototipos#iv002))

P3. O administrador solicita adicionar um gato ao catálogo. ([IV002](https://github.com/fbio17/trabalho/wiki/Prototipos#iv002))

P4. O sistema apresenta o formulário de adição. ([RNG002](https://github.com/fbio17/trabalho/wiki/Regras-de-neg%C3%B3cio#rng002), [IV003](https://github.com/fbio17/trabalho/wiki/Prototipos#iv003))

P5. O administrador preenche o formulário. ([IV003](https://github.com/fbio17/trabalho/wiki/Prototipos#iv003))

P6. O sistema valida o formulário. ([RNG003](https://github.com/fbio17/trabalho/wiki/Regras-de-neg%C3%B3cio#rng003), [RNG004](https://github.com/fbio17/trabalho/wiki/Regras-de-neg%C3%B3cio#rng004), [E1](https://github.com/fbio17/trabalho/wiki/CdU001---Especifica%C3%A7%C3%A3o-Do-Caso-de-Uso#e1-caso-o-administrador-adicione-informa%C3%A7%C3%B5es-inv%C3%A1lidas), [IV004](https://github.com/fbio17/trabalho/wiki/Prototipos#iv003))

P7. O sistema salva os dados.

P8. O caso de uso encerra.

## Fluxos Alternativos:

### A1. Caso o administrador decida excluir um gato:

A1.1. Em P2 o sistema verifica que o administrador decide excluir um gato do catálogo.

A1.2. O sistema apresentará uma mensagem. ([MSG001](https://github.com/fbio17/trabalho/wiki/mensagens#msg001))

A1.3. O sistema apresenta o formulário de exclusão. ([IV005](https://github.com/fbio17/trabalho/wiki/Prototipos#iv005))

A1.4. O administrador preenche o formulário. ([IV005](https://github.com/fbio17/trabalho/wiki/Prototipos#iv005))

A1.5. O sistema valida as informações.

A1.6. O caso de uso encerra.

### A2. Caso o administrador decida editar as informações dos gatos:

A2.1. Em P2, o sistema verifica que o administrador quer editar as informações de um gato.

A2.2. O sistema apresentará uma mensagem. ([MSG002](https://github.com/fbio17/trabalho/wiki/mensagens#msg002))

A2.3. O sistema apresenta o formulário de edição. ([IV006](https://github.com/fbio17/trabalho/wiki/Prototipos#iv006)),([RNG005](https://github.com/fbio17/trabalho/wiki/Regras-de-neg%C3%B3cio#rng005))

A2.4. O administrador preenche o formulário.

A2.5. O sistema valida as informações.

A2.5. O sistema apresenta uma mensagem. ([IV006](https://github.com/fbio17/trabalho/wiki/Prototipos#iv006))

A2.6. O caso de uso encerra.

### A3. Caso o administrador decida buscar o gato:

A3.1. Em P2, o sistema verifica que o administrador deseja buscar gatos.

A3.2. O sistema apresentará um formulário de busca.

A3.3. O administrador preenche o formulário.

A3.4. O sistema apresenta as opções de busca (adicionar, excluir, editar). ([A1](https://github.com/fbio17/trabalho/wiki/CdU001---Especifica%C3%A7%C3%A3o-Do-Caso-de-Uso#a1-caso-o-administrador-decida-excluir-um-gato), [A2](https://github.com/fbio17/trabalho/wiki/CdU001---Especifica%C3%A7%C3%A3o-Do-Caso-de-Uso#a2-caso-o-administrador-decida-editar-as-informa%C3%A7%C3%B5es-dos-gatos))

A3.5. O caso de uso encerra.

## Fluxos de Exceção:

### E1. Caso o administrador adicione informações inválidas:

E1.1. Em P6 o sistema verificou que o administrador adicionou informações inválidas no formulário de adição de gatos.([RNG006](https://github.com/fbio17/trabalho/wiki/Regras-de-neg%C3%B3cio#rng006))

E1.2. O sistema envia uma mensagem ao administrador. ([MSG003](https://github.com/fbio17/trabalho/wiki/mensagens#msg003))

E1.3. O caso de uso encerra.

### E2. Caso o administrador adicione informações que já foram adicionadas:

E2.1. Em P6 o sistema verificou que o administrador adicionou informações que já foram adicionadas.

E2.2. O sistema envia uma mensagem ao administrador. ([MSG004](https://github.com/fbio17/trabalho/wiki/mensagens#msg004))

E2.3. O caso de uso encerra.