# Nested Virtualization (Virtualização Aninhada) # 

&xrArr; Este recurso permite o uso de VM's dentro de VM's. Como o Docker utiliza uma VM através do KVM, este processo é necessário ao rodar o Docker em uma VM. 

&xrArr; Alguns requisitos são necessários para uso do aninhamento, dentre eles hardware compatível com virtualização e virtualização ativada, nenhum outro recurso de virtualização ativo além do utilizado pelo software rodando a VM. 

&xrArr; Desta forma, no caso de máquinas hospedeiras Windows, os recursos de virtualização do sistema devem ser inativados (os passos a seguir são para Windows 11 Home, versões Pró e Enterprise utilizam o Hyper-V): 

* Ativar virtualização na BIOS

* Ativar os recursos `Subsistema do Windows para Linux` e `Virtual Machine Platform`. Desativar o recurso `Plataforma de Hipervisor do Windows`.

    <img src="./media/recursos_win.png" width="300">

* Desativar o recurso de Integridade de Memória nas configurações de Segurança do Sistema. (Algum risco para a segurança, porém necessário pois este recurso funciona com virtualização de hardware, que conflita com o software da VM).

    <img src="./media/segur_win.png" width="600">

* Pode ser necessário desativar a ativação do hipervisor na inicialização com o seguinte script no terminal: 

    `bcdedit /set hypervisorlaunchtype off`

* Na aba de Processador nas configurações de sistema da máquina no VirtualBox, a opção de virtualização aninhada deve estar marcada

    <img src="./media/vbox_config_processor.png" width="600">

    >Caso essa opção esteja marcada em cinza, como não alterável, este processo pode ser realizado com o comando: `.\VBoxManage modifyvm <nome_vm> --nested-hw-virt on`. Deve ser executado na pasta onde o software está instalado.

* Na aba de aceleração, a virtualização aninhada também deve estar ativa e a interface pode ser selecionada como KVM:

    <img src="./media/vobx_config_acceleration.png" width="600">

## Tratando possíveis consequências ##

### WARNING: Spectre v2 mitigation ###

&xrArr; Com a virtualização aninhada, uma mensagem de vulnerabilidade de CPU pode passar a ser exibida na inicialização da VM. 

`WARNING: Spectre v2 mitigation leaves CPU vulnerable to RETBleed attacks, data leaks possible!`

&xrArr; A opção `--spec-ctrl` do comando VBoxManage ativa ou desativa o recurso speculation control interfaces, que adiciona uma camada de segurança para a CPU e trata o problema de segurança de informações indicado. 

`$ ./VBoxManage.exe modifyvm "nome_vm" --spec-ctrl on`

> --spec-ctrl on|off: Enables and disables the exposure of speculation control interfaces to the guest, provided they are available on the host. Depending on the host CPU and workload, enabling speculation control may significantly reduce performance

* O comando deve ser rodado na pasta de instalação do Oracle VirtualBox

&xrArr; Referências:

* https://forums.virtualbox.org/viewtopic.php?f=25&t=99390#p519261
* https://docs.oracle.com/en/virtualization/virtualbox/6.0/admin/nested-virt.html#:~:text=Oracle%20VM%20VirtualBox%20supports%20nested,functions%20to%20the%20guest%20VM.
* https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/topics
* https://forums.virtualbox.org/viewtopic.php?f=7&t=107103
