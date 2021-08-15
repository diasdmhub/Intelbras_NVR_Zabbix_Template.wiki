# How to import Intelbras NVD 3116 P Zabbix template

### 1. Abra a interface Web de Zabbix utilizando o nome de usário e senha.
_Open your Zabbix WebUI using your username and password._

### 2. Vá em `Configuration` >> `Templates`.
_Go to `Configuration` >> `Templates`._

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/conf_template.png|alt="Configuration > Templates"]]

### 3. Selecione a opção `Import`.
_Select `Import` option._

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/template_import.png|alt="Import Option right side"]]

### 4. Em `Import file`, selecione o arquivo _.yaml_ baixado e clique em `Import`.
_At `Import file`, select the downloaded _.yaml_ file and click `Import`._

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/select_import_file.png|alt="Import file selected"]]

> A template importada estará disponível na lista de templates. Você pode filtrar a lista através do campo **_Name_**.

> _The imported template should now be available from the template listing. You may filter it by at the **Name** field._

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/template_list.png|alt="Template filtered"]]

### 5. Vá em `Configuration` >> `Hosts`.
_Go to `Configuration` >> `Hosts`._

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/conf_hosts.png|alt="Configuration > Hosts"]]

### 6. Selecione o host _Intelbras NVR_ criado préviamente.
_Select your previewsly created _Intelbras NVR_ host._

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/hosts_select_nvr.png|alt="Host Selection"]]

### 7. Abra a aba `Templates` do host e clique em `Select`.
_Open the host's `Templates` tab and click `Select`._

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/hosts_link_template.png|alt="Template tab"]]

### 8. Selecione na lista a template importada _**Intelbras NVD3116P**_. Você pode filtrar a lista ao selecionar o host group `Templates/Network Devices`.
_Select your imported _**Intelbras NVD3116P**_ template from the list. You may filter the list by selecting `Templates/Network Devices` host group._

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/hosts_select_template.png|alt="Select Template"]]

### 9. A template deve aparecer como _Linked template_. Então, clique em `Update`.
The template should show up as a _Linked template_. Then, click `Update`.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/hosts_linked_template.png|alt="Linked template"]]

> Agora, aguarde alguns minutos até que o Zabbix comece a coletar dados do NVR **_Intelbras NVD 3116 P_**.
> Você deve ver novos itens, triggers e outros dados disponíveis para monitoramento.
> Se necessário, você também pode criar Dashboards personalizadas para seu dispositivo.

> Now, wait a few minutes until Zabbix starts collecting data from **_Intelbras NVD 3116 P_** NVR.
> You should see new items, triggers and other data available for monitoring.
> If needed, you can also create custom Dashboards for your device.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/custom_dashboard.png|alt="Custom Dashboard"]]


***

> Você pode encontrar mais informações sobre a [importação de templates na documentação do Zabbix](https://www.zabbix.com/documentation/current/manual/xml_export_import/templates).

> _You can find more information about [importing templates at Zabbix documentation](https://www.zabbix.com/documentation/current/manual/xml_export_import/templates)._