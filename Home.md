# Seja bem-vindo a wiki da ISP-Toolbox.

![image](https://github.com/Maxuelbm/ISP-Toolbox/assets/54376718/aeea1b03-6033-4bf9-bd8b-52f49e5291e9)

Para elaborar um ambiente virtualizado de um provedor de internet, utilizamos o nosso conhecimento na área e ferramentas importantes. Abaixo segue a nossa arquitetura para atender a necessidade do projeto.

# PNETLab

![image](https://github.com/Maxuelbm/ISP-Toolbox/assets/54376718/98106c3f-290f-4d87-b483-bbd17ab116e6)

Como base do nosso projeto, utilizamos o PNETLab, ferramenta capaz de virtualizar imagens de dispositivos de rede tais como switchs, roteadores, Firewalls etc. Nele montamos a nossa topologia, segmentamos a rede e configuramos os dispositivos que iremos utilizar. As configuração realizas para implementar o serviço do PNETLab, deixamos em uma página separada logo a direita.

# Topologia

![image](https://github.com/Maxuelbm/ISP-Toolbox/assets/54376718/2d55be77-66b2-4a4f-a7ef-a8247f3210a3)

Em nossa topologia aplicamos serviços e tecnologias como DHCP, PPPoE, OSPF, VLAN, NAT, entre outros. Analisando a figura acima, é possível acompanhar o fluxo de saída que criamos para cada computador que simula um cliente. O primeiro salto sempre será o Roteador instalado no cliente. Segundo será o servidor PPPoE responsável pelo perfil do cliente. Terceiro Será a nossa borda, equipamento responsável por prover acesso a internet a toda nossa rede. Por fim, no passo 4, o salto já estará fora do nosso domínio e irá escolher os melhores caminhos para alcançar o destino.

# Mikrotik

![image](https://github.com/Maxuelbm/ISP-Toolbox/assets/54376718/9447c477-3776-420d-a348-6830702a1397)

Para simulação dos equipamentos de rede, utilizamos as imagens do Mikrotik por serem de fácil instalação e custo benefício considerável para quem pretende iniciar como um provedor de internet. Na aba de códigos, deixamos as configurações implementados em cada dispositivo.

# Zabbix

![image](https://github.com/Maxuelbm/ISP-Toolbox/assets/54376718/b7d65319-dcda-4eeb-ae6f-41f0b9171a17)

Com o intuito de deixar o ambiente o mais semelhante possível com a área de provedores, utilizamos o Zabbix como ferramenta de monitoramento. Ferramenta bem versátil e bastante conhecida no mercado. Para instalação, foi necessário virtualizar um Ubuntu server 20.04 dentro do próprio PNETLab. Deixamos também uma página separada com o passo a passo para instalação no serviço nessa versão do Ubuntu.

# SGP

![image](https://github.com/Maxuelbm/ISP-Toolbox/assets/54376718/4dad30ed-90e8-4fd0-a3f6-2d00d9ada7b3)

Outra ferramenta bastante utilizada por provedores é o SGP, capaz de facilitar todo o gerenciamento dos clientes de um ISP. Para isso, nossa equipe conseguiu realizar a integração através de configurações aplicadas nos Mikrotiks do laboratório e no próprio sistema do SGP. 

Após conclusão do projeto, o laboratório criado poderá ser comercializado na loja do PNETLab para estudos e como ferramenta de aplicação em projetos iniciais de Provedores.