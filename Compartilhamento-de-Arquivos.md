### ![](https://github.com/alissone/windows-server/blob/main/icons/folder.svg) Compartilhamento de Arquivos

O compartilhamento de arquivos no Windows Server 2016 é uma funcionalidade poderosa que permite que os administradores criem e gerenciem compartilhamentos de arquivos na rede. Ele fornece uma maneira conveniente e eficiente de armazenar, compartilhar e colaborar em arquivos entre usuários ou grupos em um ambiente corporativo ou de rede.

> [!TIP]
> Os administradores podem definir permissões detalhadas, controlando assim o acesso a arquivos e pastas em um nível granular. Isso garante que os dados confidenciais sejam protegidos, enquanto a colaboração e o compartilhamento eficientes de arquivos são incentivados.

## Instalando File Server


<details>
  <summary>Clique para expandir</summary>

No Server Manager, clique em "Add roles and features".

<img src="https://github.com/alissone/windows-server/assets/6274136/789b09be-6177-4ebe-89aa-003481b6e5ed" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/02f322b2-79eb-4114-b0e8-0bd906fbf6e6" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/f8f73396-1fe0-4a29-88ed-fcf34dbb03bb" width="500">

Selecione "Role-based or feature-based installation" e clique em "Next"

<img src="https://github.com/alissone/windows-server/assets/6274136/46761073-e5d6-48e6-b127-f6da5f779042" width="500">

Escolha "SMB Share - Advanced"

<img src="https://github.com/alissone/windows-server/assets/6274136/2dba5ebb-421c-406b-b4de-c43ee76cc091" alt="VirtualBox_Windows Server 2016_16_06_2024_17_04_01" width="500">
Selecione nosso server

<img src="https://github.com/alissone/windows-server/assets/6274136/fac8b9f8-de4a-460d-9ad4-dd8d880b1b09" width="500">

Marque as opcoes "File Server" e "File Server Resource Manager"

<img src="https://github.com/alissone/windows-server/assets/6274136/020091e7-2ec1-4f75-b114-d96bd5201222" width="500">

Clique em "Add Features"

<img src="https://github.com/alissone/windows-server/assets/6274136/9329c86d-1ab6-4c47-818f-8d1d543f4cee" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/db2f4755-4ecf-4471-914d-c8188c131848" width="500">

E depois em "Install"

<img src="https://github.com/alissone/windows-server/assets/6274136/6b3f788a-d334-4e84-8ef3-41e2698466f0" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/4ddbb9f1-c055-4523-ba3c-6b294bc2353e" width="500">


</details>

## Filtragem

<details>
  <summary>Clique para expandir</summary>

Abra o "File Server Resource Manager" dentro do menu "Tools"

<img src="https://github.com/alissone/windows-server/assets/6274136/0f641e16-50d9-47a9-8447-3e5d2dcddc91" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/3cd46f32-f198-4031-b2ca-0b86f6fb0dae" width="500">

Dentro deste painel, pode-se definir propriedades como cotas de utilizacao, filtragem de tipos de arquivo permitidos e relatorios de uso

<img src="https://github.com/alissone/windows-server/assets/6274136/d16bca16-dba3-4717-a914-7b9bec72f354" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/a2fb25d9-3bff-412b-b76f-b5ee2717ff4b" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/b664a2bf-5d60-4d1e-9ee6-0c71d8915643" width="500">


</details>

## Criando shares

<details>
  <summary>Clique para expandir</summary>

Dentro de "File and Storage Services", entre na guia "Shares". Depois, clique com o botao direito e selecione "New Share"

<img src="https://github.com/alissone/windows-server/assets/6274136/42061923-f275-49ad-a2cc-6bf354139f0a" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/ff8f01b0-d3e9-4407-9a8c-8b595af3c713" width="500">

Escolha a pasta desejada, no servidor iremos utilizar a pasta `C:/COMPARTILHAMENTO`

<img src="https://github.com/alissone/windows-server/assets/6274136/196cfca7-be9c-4d1c-9f89-49140b85b691" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/6a1c116e-d115-43e7-a18a-f6f1fa3f0b0a" width="500">

Clique em "Next" e habilite "Encrypt data access"

<img src="https://github.com/alissone/windows-server/assets/6274136/01e7d44b-9108-4221-9f5b-d8b1d3de12cb" width="500">

Clique em "Customize Permissions" e depois em "Disable inheritance"

<img src="https://github.com/alissone/windows-server/assets/6274136/3c2d7d5c-1e8c-450f-8fa3-27146d99bc2a" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/3eb6a9ef-f3fb-40eb-a1ba-1d5d054a1735" width="500">

Confirme no botao "Remove all inherited permissions from this object.

<img src="https://github.com/alissone/windows-server/assets/6274136/28da725e-4636-41ce-8317-827e1ba2f44a" width="500">

Clique em "Select a principal"

<img src="https://github.com/alissone/windows-server/assets/6274136/a6d3c6eb-65af-4b18-857c-861aa3ac23c2" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/9f9e6f43-e88a-49e3-9042-118f2bfa1f2a" width="500">

Clique em "Advanced..." e depois em "Find Now" para listar todas as permissoes

<img src="https://github.com/alissone/windows-server/assets/6274136/097e8ab8-7cac-417f-b88d-f4c69776346b" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/4ad70cae-089f-4b3a-88eb-531014492904" width="500">

Selecione "Administrators" e confirme

<img src="https://github.com/alissone/windows-server/assets/6274136/1ce7e5ff-1225-4e82-9905-45f6b38f219e" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/960e3520-0e1c-47ab-9371-8a2ffa06de75" width="500">

Selecione "Full Control" e confirme. Repita o mesmo processo para o grupo "Users"

<img src="https://github.com/alissone/windows-server/assets/6274136/e538adb1-bf24-4241-9e76-f889ff7c0b5c" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/4d147179-6802-4b2a-b40e-22c94aa02caa" width="500">

Clique em "Next" e aplique cotas se desejar

<img src="https://github.com/alissone/windows-server/assets/6274136/6a7635c9-00e6-4b4d-a035-1c3c054c7918" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/5e75d9e1-6940-4b63-bcbf-a902f30ea3df" width="500">

Conclua o fluxo e repita o mesmo processo para o grupo de TI (removendo a permissao de usuarios). A pasta ficara disponivel atraves do IP do servidor:

<img src="https://github.com/alissone/windows-server/assets/6274136/703d4d53-2387-4c0d-a396-367906d1efd4" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/75923e73-0875-46ba-9276-2aa35a7beeb5" width="500">


