### ![](https://github.com/alissone/windows-server/blob/main/icons/printer.svg) Impressoras

A integração de impressoras no Windows Server 2016 fornece uma solução robusta e gerenciável para o gerenciamento de impressoras em rede em um ambiente. O servidor oferece uma interface de gerenciamento centralizada para todas as impressoras de rede. Os administradores podem adicionar, remover, configurar e monitorar impressoras.

> [!TIP]
> O Windows Server 2016 oferece recursos avançados de segurança, garantindo que as impressoras e as informações confidenciais nelas contidas permaneçam protegidas contra acessos não autorizados.

## Instalando Print Services

<details>
  <summary>Clique para expandir</summary>

No Server Manager, clique em "Add roles and features".

<img src="https://github.com/alissone/windows-server/assets/6274136/f98b750c-d1e7-4692-907f-9b16553055a1" alt="VirtualBox_Windows Server 2016_16_06_2024_19_40_06" width="500">

<img src="https://github.com/alissone/windows-server/assets/6274136/08600339-44f7-4620-af98-e558fac16e6f" alt="VirtualBox_Windows Server 2016_16_06_2024_19_40_19" width="500">

Selecione "Print and Document Services", marque todas as opcoes e depois clique em "Next"

<img src="https://github.com/alissone/windows-server/assets/6274136/18c70eb4-320e-492b-9123-5e7e7fc34750" alt="VirtualBox_Windows Server 2016_16_06_2024_20_03_30" width="500">

<img src="https://github.com/alissone/windows-server/assets/6274136/3989b212-78b4-40d8-b629-c9d035ddde75" alt="VirtualBox_Windows Server 2016_16_06_2024_20_03_35" width="500">

<img src="https://github.com/alissone/windows-server/assets/6274136/d07eeb59-7b27-402f-8b09-fd0070dada52" alt="VirtualBox_Windows Server 2016_16_06_2024_20_04_07" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/0194dc8b-e5aa-4986-8978-e2559269898f" alt="VirtualBox_Windows Server 2016_16_06_2024_20_04_16" width="500">

Selecione os servicos que deseja. Iremos habilitar apenas o "Print Server"

<img src="https://github.com/alissone/windows-server/assets/6274136/2ee52374-d19e-46c8-b45e-8af077d3de26" alt="VirtualBox_Windows Server 2016_16_06_2024_20_04_20" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/b1611643-3430-4901-b081-f4c7e10a6644" alt="VirtualBox_Windows Server 2016_16_06_2024_20_04_25" width="500">

Clique em "Install" e aguarde o processo

<img src="https://github.com/alissone/windows-server/assets/6274136/422de5b2-2c3d-4b4c-932b-1bff2c4ea3c9" alt="VirtualBox_Windows Server 2016_16_06_2024_20_04_36" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/0852d4e5-425e-4748-b66c-ccd304ce91d4" alt="VirtualBox_Windows Server 2016_16_06_2024_20_04_40" width="500">

Agora o menu "Print Services" ficara disponivel no Server Manager. Clique em "Tools" > "Print Management"

<img src="https://github.com/alissone/windows-server/assets/6274136/adbcaaaf-6a6e-44f2-a303-54bc208b0583" alt="VirtualBox_Windows Server 2016_16_06_2024_20_19_48" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/bef3f90b-dbab-486e-af2e-bb3d0dd84e02" alt="VirtualBox_Windows Server 2016_16_06_2024_20_20_56" width="500">


Sera possivel visualizar as impressoras disponiveis na tela a seguir

<img src="https://github.com/alissone/windows-server/assets/6274136/8069d05a-a598-48b3-882c-14ef67c46537" alt="VirtualBox_Windows Server 2016_16_06_2024_20_24_25" width="500">

</details>

## Adicionando uma impressora

<details>
  <summary>Clique para expandir</summary>

Em "Print Servers" > "Printers", clique com o botao direito e selecione "Add Printer..."

<img src="https://github.com/alissone/windows-server/assets/6274136/56df2052-4f6e-4b8e-89af-bc1593fae9c6" alt="VirtualBox_Windows Server 2016_16_06_2024_20_33_52" width="500">

Escolha o tipo de conexao e os drivers a serem utilizados

<img src="https://github.com/alissone/windows-server/assets/6274136/a39e691f-83d4-426c-8bb5-33939917baf3" alt="VirtualBox_Windows Server 2016_16_06_2024_20_35_57" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/f4969830-d804-410f-aeed-fdf941846956" alt="VirtualBox_Windows Server 2016_16_06_2024_20_36_16" width="500">

<img src="https://github.com/alissone/windows-server/assets/6274136/11f717f0-5c80-4a17-8b34-2bbfec6754a8" alt="VirtualBox_Windows Server 2016_16_06_2024_20_36_29" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/c1b7a40f-e4e5-4e88-8635-d3db7df7e71c" alt="VirtualBox_Windows Server 2016_16_06_2024_20_36_52" width="500">

Escolha o nome da impressora e conclua o assistente

<img src="https://github.com/alissone/windows-server/assets/6274136/1921d6e9-2a29-4ff1-9aa9-7d4fe7fc3c30" alt="VirtualBox_Windows Server 2016_16_06_2024_20_37_03" width="500">
<img src="https://github.com/alissone/windows-server/assets/6274136/b7a6fa60-b2f7-4b2a-ab22-5e0a279f92ca" alt="VirtualBox_Windows Server 2016_16_06_2024_20_37_11" width="500">

</details>
