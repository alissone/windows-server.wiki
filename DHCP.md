### ![](https://github.com/alissone/windows-server/blob/main/icons/dhcp.svg) DHCP

O DHCP (Dynamic Host Configuration Protocol) é um serviço de rede fornecido pelo Windows Server 2016 que gerencia e atribui automaticamente endereços IP e outras configurações de rede aos dispositivos em uma rede. O serviço DHCP elimina a necessidade de configuração manual de endereços IP em cada dispositivo de rede. 

> [!TIP]
> Além de endereços IP, o DHCP também pode fornecer outras configurações de rede necessárias para dispositivos, como máscara de sub-rede, gateway padrão, servidores DNS e servidores WINS.



## Instalando Servidor DHCP

<details>
  <summary>Clique para expandir</summary>



![VirtualBox_Windows Server 2016_16_06_2024_23_19_02](https://github.com/alissone/windows-server/assets/6274136/27f3da63-6ea7-4614-b396-c6a279682f6d)

![VirtualBox_Windows Server 2016_16_06_2024_23_21_41](https://github.com/alissone/windows-server/assets/6274136/c18146a0-08dc-48cb-a48a-077f7e6750ce)

![VirtualBox_Windows Server 2016_16_06_2024_23_21_47](https://github.com/alissone/windows-server/assets/6274136/1434d212-82d4-4fc9-b2d9-bc2541cd584c)

![VirtualBox_Windows Server 2016_16_06_2024_23_21_56](https://github.com/alissone/windows-server/assets/6274136/e74c228c-0583-430f-af5f-59b1eece11d6)

![VirtualBox_Windows Server 2016_16_06_2024_23_22_00](https://github.com/alissone/windows-server/assets/6274136/ee09c53a-1c4f-4bec-ba32-0d1e2f534bae)

![VirtualBox_Windows Server 2016_16_06_2024_23_22_52](https://github.com/alissone/windows-server/assets/6274136/918a3a8d-3d2f-4a8d-a4db-d96532a88440)

</details>

## Configurando DHCP

<details>
  <summary>Clique para expandir</summary>

No Server Manager, clique em "Tools" > "DHCP"

![VirtualBox_Windows Server 2016_16_06_2024_23_42_09](https://github.com/alissone/windows-server/assets/6274136/d2f63d54-862d-45a5-9d2f-2c8298e605a9)

Clique com o botao direito em IPv4 e selecione "New Scope..."

![VirtualBox_Windows Server 2016_16_06_2024_23_42_50](https://github.com/alissone/windows-server/assets/6274136/54593e01-9290-4fd4-845a-f8269a2966f3)

Insira o nome do Scope e a faixa de IP

![VirtualBox_Windows Server 2016_16_06_2024_23_46_58](https://github.com/alissone/windows-server/assets/6274136/146cb466-0dec-45f9-97de-a29ac8b77652)



![VirtualBox_Windows Server 2016_16_06_2024_23_47_45](https://github.com/alissone/windows-server/assets/6274136/6b3a4f96-b98b-4d40-8bf2-6dc439a676c0)

![VirtualBox_Windows Server 2016_16_06_2024_23_49_37](https://github.com/alissone/windows-server/assets/6274136/944aa5eb-96f9-4bec-8d62-f5412328bde2)

Configure Gateway e servidor de DNS



![VirtualBox_Windows Server 2016_16_06_2024_23_53_25](https://github.com/alissone/windows-server/assets/6274136/ff07757b-cc85-43e8-b5c8-7fc062794cdf)

![VirtualBox_Windows Server 2016_16_06_2024_23_53_59](https://github.com/alissone/windows-server/assets/6274136/c9a2fb55-7e9c-4f6f-bad0-9955d45a6bfd)

![VirtualBox_Windows Server 2016_16_06_2024_23_54_22](https://github.com/alissone/windows-server/assets/6274136/120a1568-23bb-49cf-82e5-0ee3ad137a25)



![VirtualBox_Windows Server 2016_16_06_2024_23_54_39](https://github.com/alissone/windows-server/assets/6274136/5f26fae5-df3a-44b6-95ce-a122114df87b)


![VirtualBox_Windows Server 2016_16_06_2024_23_54_43](https://github.com/alissone/windows-server/assets/6274136/818de1fe-305c-491f-860f-2c9b9b336eb7)

![VirtualBox_Windows Server 2016_16_06_2024_23_54_59](https://github.com/alissone/windows-server/assets/6274136/99132b99-e058-4cc2-b0b8-cccf5c2cf98e)

