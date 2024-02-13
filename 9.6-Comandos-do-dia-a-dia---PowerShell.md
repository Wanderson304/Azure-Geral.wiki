**Comandos do dia a dia**

**Enable Script Execution in PowerShell** <br>
Set-ExecutionPolicy RemoteSigned

****Exibir opções de comandos**** <br>

gcm -Module Azure* -Verb [Nome do comando] <br>

      Exemple: 
      Show connection command:
      gcm -Module Azure* -verb connect

**Install AzureRM** <br>
install-module AzureRM

**Install Azure** <br>
install-module Azure

**Connect to an azure account** <br>
Connect-AzureRmAccount <br>

      Obs: 
      Before install the module AzureRm
      install-module AzureRM

      If necessary, import the AzureRM module
      Import-Module AzureRM 
    
**Verificar se PowerShell_RM est[a instalado** <br>
Get-Module PowerShellGet -list | Select-Object Name,Version,Path

**Exibir as assinaturas da conta** <br>
Get-AzSubscription 

**Exibir todos os grupos de recursos** <br>
Get-AzResourceGroup 
