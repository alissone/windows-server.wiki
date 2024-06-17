###       ![](https://github.com/alissone/windows-server/blob/main/icons/user-settings.svg) Active Directory 


AD DC (Active Directory Domain Controller): Um controlador de domínio é um servidor que executa o papel de armazenar e gerenciar a base de dados do Active Directory para um domínio. É responsável por autenticar e autorizar usuários, gerenciar políticas de grupo e fornecer serviços de diretório centralizados. Cada domínio no Active Directory deve ter pelo menos um controlador de domínio.

AD DS (Active Directory Domain Services): O Active Directory Domain Services é um papel ou serviço que pode ser instalado em um servidor Windows. O AD DS inclui os componentes e ferramentas necessários para criar e gerenciar um domínio do Active Directory, incluindo o banco de dados do AD, o serviço de diretório LDAP, o DNS (Domain Name System) e o serviço de replicação.

###       ![](https://github.com/alissone/windows-server/blob/main/icons/user-settings.svg) Acesso do Cliente 

Acesso do Cliente: sao configurações e políticas que determinam como os dispositivos e usuários acessam os recursos da rede, incluindo conexões de rede, nomes de domínio e resolução de nomes.

> [!TIP]
> Com estas ferramentas pode se customizar a hierarquia de permissões de acordo com as regras de negócio da empresa

## Adicionando AD DC ao servidor

<details>
  <summary>Clique para expandir</summary>

No Server Manager, clique em "Add roles and features".

<img src="https://github.com/alissone/windows-server/assets/6274136/84827d7c-078d-48f3-9f39-90f088afc5af" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/dc58252c-2303-4f60-9dd8-d005a7e57e2e" width="500">


O assistente para adicionar funções e recursos será iniciado. Clique em "Next" na página inicial.

<img src="https://github.com/alissone/windows-server/assets/6274136/a7e9a422-f3a8-4991-b4f0-c797ecad7011" width="500">


Selecione "Role-based or feature-based installation" e clique em "Next".

<img src="https://github.com/alissone/windows-server/assets/6274136/471936a6-cf64-4da7-9649-6589af6a3591" width="500">


Selecione o servidor apropriado no seu pool de servidores e clique em "Next".

<img src="https://github.com/alissone/windows-server/assets/6274136/e6b2b75f-ad24-47e9-b041-6151d5e21e6d" width="500">


Expanda "Active Directory Domain Services" na lista de funções. Você verá uma janela pop-up pedindo para adicionar recursos necessários para o AD DS. Clique em "Add Features". Clique em "Next" até chegar à página "Features". Aqui você pode adicionar recursos adicionais, se necessário.


<img src="https://github.com/alissone/windows-server/assets/6274136/33b0887d-08db-4f53-b089-5e971f690abd" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/4892dd4e-dd4d-4692-9a1c-f703bfc9c7f1" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/9c051c75-9bdf-48c3-a4e1-901a2f12a39c" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/e195a2b0-99d3-43bd-b39d-903c32093f6b" width="500">

Clique em "Next" novamente. Quando você chegar à página do AD DS, clique em "Next".

<img src="https://github.com/alissone/windows-server/assets/6274136/6e904c03-e31e-4584-b1c4-8ca6d9b987ac" width="500">


Na página de confirmação, revise as seleções e clique em "Install".

<img src="https://github.com/alissone/windows-server/assets/6274136/4f484b2b-d572-442f-b226-15f9be00ebac" width="500">

Aguarde enquanto os componentes necessários são instalados. Quando a instalação for concluída, você verá uma mensagem de sucesso.

<img src="https://github.com/alissone/windows-server/assets/6274136/3a1bd8cf-b760-4772-9ba7-ec978b95277b" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/721ad60e-4ee1-48b6-995f-59abf825ad9d" width="500">

</details>

## Configurando Domain Controller

<details>
  <summary>Clique para expandir</summary>

Clique em "Promote this server to a domain controller" e clique em "Next".

<img src="https://github.com/alissone/windows-server/assets/6274136/555b788c-a6d6-4811-bb97-4ab303a3fe4b" width="500">


No assistente de configuração do AD DS, selecione "Add a new forest" e insira um nome de domínio DNS para o seu domínio. Por exemplo, "example.com". Clique em "Next".

<img src="https://github.com/alissone/windows-server/assets/6274136/c3dff556-b418-4ecd-84f5-442285eaca29" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/42ed71b5-0100-4bb3-bee8-0369bfb22198" width="500">

<img src="https://github.com/alissone/windows-server/assets/6274136/db8c5a99-4cb8-4926-95c4-e033d33854ef" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/789450f1-3384-4d8a-97dc-3d014547832d" width="500">


Especifique as credenciais de administrador para o novo domínio e forneça uma senha segura. Clique em "Next".

<img src="https://github.com/alissone/windows-server/assets/6274136/0a75b764-5dfb-4b72-9d5b-c7c62c4a3f95" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/9d412677-00fb-4547-b9bf-265d87e77750" width="500">

Clique em "Next".

<img src="https://github.com/alissone/windows-server/assets/6274136/891c22e9-4641-4a7b-854e-ad4b7db1b748" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/e741b380-d65f-4290-a2b7-675fb87b2b59" width="500">


Forneça as informações necessárias para o nome de dominio do NetBIOS. Clique em "Next".

<img src="https://github.com/alissone/windows-server/assets/6274136/ee40dba3-81de-47dc-8873-bc2ec810d73c" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/b45235bb-8629-4ae6-b23d-6a4d422d84ef" width="500">


Revise as opções de caminho e nome do banco de dados, logs e SYSVOL. Você pode aceitar os padrões ou personalizá-los de acordo com suas necessidades. Clique em "Next".

<img src="https://github.com/alissone/windows-server/assets/6274136/24738570-a6d5-4bf3-a374-015450cf5d57" width="500">

Na página de revisão, verifique se todas as configurações estão corretas. Se tudo estiver bem, clique em "Next" para iniciar a configuração do AD DS.

<img src="https://github.com/alissone/windows-server/assets/6274136/04a798a0-2659-4e00-8eea-9c3395700d66" width="500">


Aguarde enquanto o assistente configura o controlador de domínio. Quando concluído, o servidor será reiniciado automaticamente.

<img src="https://github.com/alissone/windows-server/assets/6274136/6b08014a-9e88-4f4f-aa25-2d6cd29f2a64" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/a23539e6-8a87-4cbb-b143-0a245a80d6ba" width="500">

Após o reinício, faça login no servidor com as credenciais de administrador de domínio.

<img src="https://github.com/alissone/windows-server/assets/6274136/92cec23a-e28f-4762-b5f0-f664ce6d8f97" width="500">


Verifique se o AD DS está configurado corretamente acessando o Centro Administrativo do Active Directory e garantindo que o domínio e os usuários sejam exibidos corretamente.

<img src="https://github.com/alissone/windows-server/assets/6274136/484ab9ef-7ecf-44ea-80de-951621cf3312" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/593dc891-84ff-4d95-9b02-6c1bb3c9e2e3" width="500">

Vamos verificar a lista de computadores disponiveis no AD DS

<img src="https://github.com/alissone/windows-server/assets/6274136/e397acdb-2029-4640-b7cc-436404dded18" width="500"> <img src="https://github.com/alissone/windows-server/assets/6274136/f25e81fd-4cc0-459f-95ac-04ac5ea66e2c" width="500">

<img src="https://github.com/alissone/windows-server/assets/6274136/d769b2cb-0138-4360-9892-be7b572454c8" width="500"> <img src="https://github.com/alissone/windows-server/assets/6274136/434e6c6a-5cac-4e95-aa4d-0bbf0cd53623" width="500">

</details>

## Configurando DNS

<details>
  <summary>Clique para expandir</summary>

No Server Manager, clique em Tools > DNS

<img src="https://github.com/alissone/windows-server/assets/6274136/de144022-6ca9-4493-b930-5607633a626e" width="500">

Expanda a arvore no painel lateral esquerdo

<img src="https://github.com/alissone/windows-server/assets/6274136/f49ce166-262b-40d0-8bc9-07a2c3785e3e" width="500"> <img src="https://github.com/alissone/windows-server/assets/6274136/96ec2ee6-63e2-4f87-b2de-a6ec791921a6" width="500">

Clique com o botao direito e selecione "New Host (A or AAAA)"

<img src="https://github.com/alissone/windows-server/assets/6274136/a1dfa834-b401-4b6b-b8b2-eb28bddde3e2" width="500"> <img src="https://github.com/alissone/windows-server/assets/6274136/19a60643-7d13-4a86-9a62-b18137119a2d" width="500">

Insira o nome de dominio desejado e clique em "Add Host"

<img src="https://github.com/alissone/windows-server/assets/6274136/692763ab-7aaa-4a9b-8e2c-28777c914224" width="500"> <img src="https://github.com/alissone/windows-server/assets/6274136/ed2827a3-e036-402e-a2b2-8e7847d10be5" width="500">

## Criando usuarios

No Server Managar, va em "Tools" > "Active Directory Users and Computers"

<img src="https://github.com/alissone/windows-server/assets/6274136/56dbe504-5baa-4b48-b487-69a19e836049" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/51c53dbf-a3b3-4008-a1b2-45cf7a51912c" width="500">

Clique com o botao direito no seu AD e selecione "New" > "Organizational Unit". Preencha os dados de cada setor conforme necessario.

<img src="https://github.com/alissone/windows-server/assets/6274136/19eee8b6-484d-451a-a6aa-80cd16273a0e" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/58029e78-381a-4925-bd6a-7cf245c3207e" width="500">

Apos criar as Organizational Units, crie usuarios clicando com o botao direito no setor, e selecionando "New" > "User"

<img src="https://github.com/alissone/windows-server/assets/6274136/ad46de97-5563-4ac7-b3ac-715178c62d91" width="500">

Preencha os dados de cada usuario conforme desejado, incluindo Nome, Login e Senha.


<details>
  <summary>Criamos o usuario Joao Maria, no setor RECEPCAO:</summary>
  
<img src="https://github.com/alissone/windows-server/assets/6274136/10039659-77b6-4cf5-8824-29e0789287b5" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/1e32bba8-d732-428a-b4c0-5670ae65d027" width="500">

<img src="https://github.com/alissone/windows-server/assets/6274136/9090202e-51a6-4480-87d5-81febdf27126" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/f0564127-c5b7-497e-8899-13fad10f61c8" width="500">

</details>

<details>
  <summary>E o usuario Alisson Damasceno, no setor TI:</summary>
  


<img src="https://github.com/alissone/windows-server/assets/6274136/4cfbfa46-e3a5-4956-b4f7-53b12cdaf284" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/ddeb1af1-3256-4828-9e80-3c0405632236" width="500">

<img src="https://github.com/alissone/windows-server/assets/6274136/76182396-3156-4242-a277-32ba78179386" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/158a58de-7e1b-4342-9a98-0c6dde22f958" width="500">

</details>


</details>


## Criando politicas de grupo para cada setor

<details>
  <summary>Clique para expandir</summary>

No Server Manager, clique em "Tools" > "Group Policy Management"

<img src="https://github.com/alissone/windows-server/assets/6274136/1b54a972-e0f7-427a-9361-0e9f0849a3c3" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/f1859bdc-d9c1-495a-b8d5-688cf05d7e94" width="500">

Pode expandir a arvore na esquerda ate o setor desejado, clicar com o botao direito e selecionar "Create a GPO in this domain, and Link it here..."

<img src="https://github.com/alissone/windows-server/assets/6274136/be163023-ed4f-48b9-b5a3-6284616d3324" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/b1678dad-24aa-4a67-ad23-aa05713c071a" width="500">

<img src="https://github.com/alissone/windows-server/assets/6274136/8f9fb337-a97a-49ba-ad4e-c6461dbf940e" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/a8205dc2-e797-4c28-9332-d43bf0ba3242" width="500">

Agora sera possivel editar qualquer propriedade desse grupo clicando com o botao direito > "Edit..."

<img src="https://github.com/alissone/windows-server/assets/6274136/88a8b60e-43ec-4926-b37f-6b992b8130b2" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/43157df8-818a-4988-9f76-63c87739dbcb" width="500">

</details>

## O que posso fazer agora?

<details>
  <summary>Clique para expandir</summary>

_


Atraves do Group Policy Management Editor, se torna possivel definir uma vasta gama de customizacoes para os perfis de usuários , por usuários ou por grupos, como por exemplo:

* **Atribuir permissões a recursos**: Você pode controlar o acesso dos usuários a pastas, arquivos e outros recursos de rede. Você pode conceder ou negar permissões, como leitura, gravação, modificação ou exclusão, a usuários ou grupos específicos.

* **Configurar perfis de usuário**: Você pode gerenciar os perfis de usuário, incluindo perfis móveis e obrigatórios. Você pode especificar locais de pasta base, redirecionar pastas (como Documentos ou Área de Trabalho) para um compartilhamento de rede e gerenciar configurações de roaming para perfis de usuário.

* **Restringir acesso a aplicativos**: Você pode controlar quais aplicativos os usuários podem executar. Você pode permitir ou negar acesso a aplicativos específicos, bem como configurar regras de controle de aplicativos para bloquear ou permitir aplicativos com base em critérios definidos.

* **Configurar scripts de logon e logoff**: Você pode atribuir scripts para serem executados automaticamente quando um usuário fizer logon ou logoff. Esses scripts podem ser usados para configurar o ambiente do usuário, mapear unidades de rede ou executar outras tarefas automatizadas.

* **Definir políticas de senha**: Você pode definir requisitos de complexidade de senha, duração, histórico e comprimento, bem como configurar configurações de bloqueio de conta e redefinição de senha. Essas políticas ajudam a garantir a segurança das senhas dos usuários.

* **Restringir configurações do sistema**: Você pode controlar as configurações do sistema, como configurações de desktop, temas, proteção de tela, opções de energia ou até mesmo desabilitar o acesso a determinadas partes do sistema, como o Painel de Controle ou as Configurações.

* **Configurar políticas de auditoria**: Você pode definir políticas de auditoria para monitorar atividades de usuário, como logons bem-sucedidos ou malsucedidos, acesso a objetos ou alterações de política. Isso ajuda a manter um registro de atividades confidenciais ou suspeitas.

* **Gerenciar instalações de software**: Você pode usar políticas de grupo para implantar e gerenciar instalações de software em computadores de usuário. Você pode especificar aplicativos que devem ser instalados automaticamente ou disponibilizados para instalação sob demanda.

* **Configurar restrições de dispositivo**: Você pode controlar o uso de dispositivos externos, como unidades USB, impressoras ou dispositivos Bluetooth. Você pode permitir ou negar o acesso a esses dispositivos ou até mesmo restringir o uso com base no tipo de dispositivo ou ID exclusiva.

* **Personalizar o menu Iniciar e a barra de tarefas**: Você pode personalizar a aparência e o comportamento do menu Iniciar e da barra de tarefas para os usuários, incluindo quais atalhos são exibidos, quais programas são fixados e como os itens são organizados.

</details>
