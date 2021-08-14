# How to import Intelbras NVD 3116 P Zabbix template

### 1. Open your Zabbix WebUI using your username and password.

### 2. Go to `Configuration` >> `Templates`.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/conf_template.png|alt="Configuration > Templates"]]

### 3. Select `Import` option.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/template_import.png|alt="Import Option right side"]]

### 4. At `Import file`, select the downloaded _.yaml_ file and click `Import`.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/select_import_file.png|alt="Import file selected"]]

> The imported template should now be available from the template listing. You may filter it by at the **_Name_** field.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/template_list.png|alt="Template filtered"]]

### 5. Go to `Configuration` >> `Hosts`.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/conf_hosts.png|alt="Configuration > Hosts"]]

### 6. Select your previewsly created _Intelbras NVR_ host.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/hosts_select_nvr.png|alt="Host Selection"]]

### 7. Open the host's `Templates` tab and click `Select`.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/hosts_link_template.png|alt="Template tab"]]

### 8. Select your imported _**Intelbras NVD3116P**_ template from the list. You may filter the list by selecting `Templates/Network Devices` host group.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/hosts_select_template.png|alt="Select Template"]]

### 9. The template should show up as a _Linked template_. Then, click `Update`.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/hosts_linked_template.png|alt="Linked template"]]

> Now, wait a few minutes until Zabbix starts collecting data from **_Intelbras NVD 3116 P_** NVR.
> You should see new items, triggers and other data available for monitoring.
> You can also create custom Dashboards for your devices if needed.

[[https://github.com/diasdmhub/Intelbras_NVD3116P_Template/blob/main/images/custom_dashboard.png|alt="Custom Dashboard"]]