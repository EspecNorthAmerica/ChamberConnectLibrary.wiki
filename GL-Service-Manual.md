[TOC]

# 1 Service Menu Overview 

This document describes the procedures for configuring the GL service menu and is intended solely for ESPEC technicians and engineers with advanced expertise in GL system settings.

| CAUTION  | CAUTION                            |
|----------|------------------------------------|
| PROHIBIT | **Do not use this [Service page]** |
|          | Only ESPEC service representatives use this function to adjust the setting parameters. Altering settings without authorization at your own discretion can cause accidents. ESPEC is not responsible for damages or injuries caused by user-adjusted parameters. |


## 1.1 Service Page

The Service page is located in the Setup menu, under the Configuration submenu. The user logged in by the GL system as the localhost user on the HMI can access the Service page via Setup in the menu bar or the system menu via the hamburger button. 

![Service page on the HMI](https://bitbucket.org/repo/yRoG7Eb/images/3625386737-service-page-localhost-001.png)

If a user logs in remotely via a Web browser from a PC on the local network, they must have read/write privileges for the Setup menu in order to access the Service page. If the Service page is grayed out, that user lacks read/write privileges to the Service page.  

# 1 Service Menu Overview 

This document describes the procedures for configuring the GL service menu and is intended solely for ESPEC technicians and engineers with advanced expertise in GL system settings.

| CAUTION  | CAUTION                            |
|----------|------------------------------------|
| PROHIBIT | **Do not use this [Service page]** |
|          | Only ESPEC service representatives use this function to adjust the setting parameters. Altering settings without authorization at your own discretion can cause accidents. ESPEC is not responsible for damages or injuries caused by user-adjusted parameters. |


## 1.1 Service Page

The Service page is located in the Setup menu, under the Configuration submenu. The default localhost user on the HMI can access the Service page via the Setup option in the menu bar or through the system menu (hamburger button).

![Service page on the HMI](https://bitbucket.org/repo/yRoG7Eb/images/3625386737-service-page-localhost-001.png)

If a user logs in remotely via a Web browser from a PC on the local network, they must have read/write privileges for the Setup menu in order to access the Service page. If the Service page is grayed out, that user lacks the write privilege for the Setup menu (see figure below).

![Service page disabled](https://bitbucket.org/repo/yRoG7Eb/images/3162453210-service-page-remote-001.png)

## 1.2 Accessing the Service Page

The Service page is password protected. Contact ESPEC customer service for assistance regarding the password to the Service page. The following procedure outlines the steps to access the Service page via the Menu bar. 

**_Procedure:_** 

1. Select **Setup** on the menu bar (or the Setup button on the home page)
2. Select **Configuration**
3. Select **Service** (see arrow)
4. Enter the password and select **Submit**

    ![Logging in to the Service page](https://bitbucket.org/repo/yRoG7Eb/images/3521979888-login-to-service-menu-001b.png)

Once authentication is successful, the Service page appears as shown below, with its configuration settings organized into three categories.

![The Service apge](https://bitbucket.org/repo/yRoG7Eb/images/2848918969-gl-service-menu-003b.png)

1. General Service configuration options
2. Server Setup options
3. PLC and Chamber Setup Actions 

Each group will be outlined and explained in the following chapters. 

# 2 General Service Configuration

This chapter provides an overview of the general configuration options available for all components and devices in the GL chamber.

## 2.1 Analog Input Calibration/Configuration 

Calibration and configuration for all devices in the chamber are managed on this page. Each device is presented in a row format and requires both an input value and a calibration type, which must be specified in the designated fields. The remaining parameters include maximum and minimum input values, scaled values, alarm values, as well as offset, delay and filter settings. 

![Device calibration and configuration](https://bitbucket.org/repo/yRoG7Eb/images/1648695910-S2_1-analog-002a.png)

To configure or modify the settings on other devices on the list, apply the paging buttons or scroll bar (described in the following table) to locate the desired device.

| Number| Name      | Description |
|-------|-----------|-----------------------|
| 1     | Scroll bar | Drag the scroll bar up/down to move the page up/down; tab on the top/bottom arrow to gradually move up/down | 
| 2     | Top Page   | Apply this button to get to the top page |
| 3     | Paging Up  | Apply this button to scroll up the list per page |
| 4     | Up   | Apply this button to scroll up the list per entry line |
| 5     | Down | Apply this button to scroll down the list per entry line |
| 6     | Paging Down | Apply this page button to scroll down the list per page |
| 7     | Bottom Page | Apply this button to get to the bottom page |

## 2.2 Control Loop PID Configuration 

The Control Loop PID page comprises one or more configuration panes supporting temperature-only or combined temperature and humidity control, etc. Each pane (see figure below) allows parameter settings for PIDs related to temperature-only, temperature/humidity, and other available configurations. The following figure depicts a typical chamber equipped with PID control loops for temperature and humidity. 

![Control Loop PID page](https://bitbucket.org/repo/yRoG7Eb/images/1565585863-S2_2-ctrl-loop-PID-002.png)

## 2.3 Digital Input Configuration 

The Digital Input Configuration page provides a table of selectable alarm triggers. The checkboxes in the second column can be selected to suppress or deselected to allow alarm trigger for each device. When the checkbox for a device is enabled, as depicted in the table, the corresponding alarm is suppressed. The unchecked boxes allow alarms to trigger. When an alarm is triggered, it displays Alarm ID and a brief description of the cause.

![Digital Input configuration page](https://bitbucket.org/repo/yRoG7Eb/images/2277507289-S2_3-digital-input-alarms-001.png)

## 2.4 Miscellaneous Settings 

The Miscellaneous Settings page contains a table of the selectable setting values for miscellaneous items used during GL operation. These items are identified as tags and are displayed in the first column. The setting values in the Value field designate their threshold operation value. For instance, as indicated in the description (last column), when the temperature set point is lower than the threshold value specified in the Value column, the refrigeration system will run in cascade mode (if possible). 

![Miscellaneous threshold value setting](https://bitbucket.org/repo/yRoG7Eb/images/719275834-S2_4-misc-002.png)

## 2.5 Refrigeration Configuration (High Side) 

The High Side Refrigeration Configuration page provides separate panes to adjust control settings on ELV, Super Heat and Pressure. Different options of refrigerant type for the high-side system can be selected from the refrigerant list in the ELV pane. Maximum and minimum values of ELV can be adjusted by entering new values in the designated fields, along with the startup pulse and startup temperature. 

The Superheat pane allows adjustment of the set value, as well as PB, Ti, and Td parameters by entering new values in the corresponding fields.

The Pressure pane provides controls for configuring the maximum and minimum set values, as well as PB, Ti, and Td parameters, through entry of new values in the corresponding fields.

The Misc. pane provides an option to configure the startup delay by entering the desired delay time in seconds.

![Low-side system refrigeration configuration options](https://bitbucket.org/repo/yRoG7Eb/images/3445331145-S2_6-refrig-low-side-001a.png)

## 2.6 Refrigeration Configuration (Low Side)

The Low Side Refrigeration Configuration page provides dedicated panes for configuring ELV, superheat, and pressure control parameters. The refrigerant type for the low-side system can be selected from the refrigerant list within the ELV pane. Maximum and minimum values of ELV can be adjusted by entering new values in the designated fields, along with the startup pulse and startup temperature. 

The Superheat pane allows adjustment of the set value, as well as PB, Ti, and Td parameters by entering new values in the corresponding fields.

The Pressure pane provides controls for configuring the maximum and minimum set values (psi), as well as PB, Ti, and Td parameters, through entry of new values in the corresponding fields.

The Misc. pane provides an option to configure the startup delay by entering the desired delay time in seconds.

![Low-side system refrigeration configuration options](https://bitbucket.org/repo/yRoG7Eb/images/92243277-S2_6-refrig-low-side-001a.png)

## 2.7 Humidity Control Configuration 

The Humidity Control Configuration page contains a table of the selectable values for humidity related features during GL operation. These features are identified as tags and are displayed in the first column. Each item’s (or feature’s) behavior is determined by its value (or its checkbox) in the Value column. Each entry in the Value column can be adjusted. 

For example, under the **HumiDevEnable** entry (see arrow), a value of 2 &deg;C defines the allowable deviation between the temperature setpoint and the actual process temperature before humidity control is activated. A different deviation value can be used to set the condition for enabling the humidity control. 

![Control setting for Humidity activation](https://bitbucket.org/repo/yRoG7Eb/images/2183212133-S2_7-hunid-ctrl-001a.png)

The description column provides the detail of this action.

## 2.8 Humidity Gain Table 

The Humidity Gain page provides setting options for the temperature setpoint configuration and the PB multiplier. Humidity PIDs can be adjusted by applying the multiplier to the PB on the specific entry in the table (see figure below).  

![Humidity gain and adjustment on PB multiplier](https://bitbucket.org/repo/yRoG7Eb/images/2741297892-S2_8-humidity-gain-001.png)

## 2.9 Power Saver Dehumid Limit Table 

The Power Saver Dehumid Limit page provides setting options for the heater control power (%) and the maximum dehumidification power (%). This function defines the dehumidification power limit relative to the heater control power. As shown in the figure below, values in both columns (heater control power and maximum dehumidification power) can be adjusted by entering new values.

![Adjustment table for heater control and dehumidification power](https://bitbucket.org/repo/yRoG7Eb/images/316681311-S2_9-power-saver-humid-001.png)

## 2.10 Power Saver Humid Limit Table 

The Power Saver Humid Limit page provides setting options for the cooling control power (%) and the maximum humidification power (%). This feature limits the humidification power based on the selected cooling control power. As shown in the figure below, values in both columns (cooling control power and maximum dehumidification power) can be adjusted by entering new values.

![Adjustment table for cooling control and humidification power](https://bitbucket.org/repo/yRoG7Eb/images/4044073287-S2_10-power-humid-saver-001.png)

## 2.11 Dehumid SSR Output Limit Table 

The Dehumid SSR Output Limit page provides setting options for the temperature set point and maximum SSR dehumidification power(%). This function defines the SSR dehumidification power limit relative to the temperature set point. As shown in the figure below, values in both columns (temperature set point and maximum SSR dehumidification power) can be adjusted by entering new values.

![Adjustment table for temperature setpoint and humidification power](https://bitbucket.org/repo/yRoG7Eb/images/2663005645-S2_11-dehumid-SSR-001.png)

# 3 Server Setup 

This chapter provides an overview of the services on the GL system. 

![Server setup pane](https://bitbucket.org/repo/yRoG7Eb/images/2760819171-Server-setup-pane-001.png)

## 3.1 A: System Logs

The Server Settings page the entire set of operations and system processes can be monitored, managed and controlled. This page contains a long list of different groups of services to support EWC maintain a smooth operation. Different services are categorized as tabs in the service bar (indicated by the arrow in the figure).

(INSERT IMAGE) 

## 3.2 B: Chamber Interface Setup 

The Chamber Interface submenu plays a crucial role in the configuration of EWC and chamber for control and operation. Configuration involves selecting the right chamber category, model type and controller, as well as any optional features available for the said chamber. Next, a proper communication protocol between the chamber and EWC must be established. The type of controller dictates the type of communication protocol.

(INSERT IMAGE) 

### 3.2.1 Simple Setup Mode  

Under the Simple option, communication between the chamber and EWC is configured through three predetermined parameters: (1) Chamber Category, (2) Chamber Model and Controller, (3) Communication Interface. They are depicted in the following figure.

(INSERT IMAGE) 

### 3.2.2 Expert Setup Mode 

The list of settings in the expert option is a configuration that was applied using the settings in the simple option. All settings initially applied in the simple option were stored in the expert list. Once applied and stored in the expert list, the settings shown in the simple option may not reflect the actual configuration between the chamber and EWC. Therefore, the correct interface and chamber settings must be examined in the list of the expert option.

(INSERT IMAGE) 

The expert option offers flexibility for customizing the interface configuration for the intended chamber. Only an operator with knowledge of the PLC configuration and the yaml syntax should modify the settings. Knowledge of the PLC features and its I/O modules is required to successfully configure EWC to connect to and use the chamber. The expert option consists of a list or set of parameters structured in yaml syntax, as depicted in the following figure. EWC scans this file and parses the parameters to apply the settings for chamber operation.

The contents in this yaml file begins with the sample rate configuration and the type of interface used for communication, indicated by the arrow. The list continues with all the available features and specifications of the chamber that include temperature, humidity and vibration range.

Custom configuration can follow any one of these two methods:

Content Modification: Modify the contents of the yaml file, with an appropriate yaml syntax and data structure. For the new settings to take effect, click the Save button.

Uploading Yaml File: Click the Import button to upload the yaml configuration file from the local computer. The contents of this file must follow the syntax and data structure of yaml.

It is important to have a backup of the original yaml file listed on this page. Click the Export button (down-arrow) in the upper-right corner to download the yaml file to store on the local computer. This file can be used to quickly restore the chamber interface settings.

## 3.3 C: Setting Database 


(INSERT IMAGE) 


### 3.3.1 Chambers

This section provides information for chamber configuration using the Expert configuration mode. 

(INSERT IMAGE) 

### 3.3.2 Chambers Vars 


(INSERT IMAGE) 

### 3.3.3 System Vars 


(INSERT IMAGE) 

## 3.4 D: Server 

The Server Settings page is the ``flight control center'' for EWC, where the entire set of operations and system processes can be monitored, managed and controlled. This page contains a long list of different groups of services to support EWC maintain a smooth operation. Different services are categorized as tabs in the service bar (indicated by the arrow in the figure).

By default, the Server Settings page displays the Server tab (see the following figure) that provides the status of hardware and software resources of EWC, grouped into five separate panes: (1) Processor, (2) Memory, (3) Storage, (4) Processes and (5) Miscellaneous.

The Processor pane provides a quick summary of the CPU clock speed, its status and current utilization. Available physical memory (called RAM) displayed in the Memory pane can be used to assess EWC's performance if it suddenly becomes non-responsive.

Information about the embedded system and EWC itself is revealed in the Storage pane which lists the partitions and their current usage. The embedded system is kept secured with the root partition (called /) mounted as read-only, designated under the Mode column as RO. The first root partition being used by the embedded system is /dev/mmcblk0p2. The second root partition (inactive and thus not listed) uses /dev/mmcblk0p3 as its device name. This partition will be used to perform a system update to switch EWC to run on it upon a successful update; and the process perpetuates between /dev/mmcblk0p2 and /dev/mmcblk0p3 indefinitely for as long as update requires.

(INSERT IMAGE) 

Data collected from the chamber will be stored on a separate storage device with 8GB of storage capacity mounted as /appdata. An operator can use this information to determine when the logged data will use up all the available storage space and when it should be deleted to free up storage space. EWC also monitors the size of the data file to ensure there is always enough storage space for it.

A list of different services (i.e., processes) is depicted under the Processes pane, showing all currently running processes that are supporting EWC and its operations. All of which are being managed (or controlled) by the services in the SERVICE tab. The Miscellaneous pane keeps a log of EWC operation, such as uptime or downtime.

The second tab in the service bar is SERVICE API-CHAMBER. This tab (indicated by the arrow) manages a process called wsgi which is responsible for defining a standard interface for communication between an application or framework and a web server. It basically defines an API interface to support other protocols.


Over time, disruption by various conditions may affect these services. Sometimes, a certain set of services (called daemons) running in the background may get interrupted or hung and must be restarted to bring them back to normal operation. Individual services that hang can also be restarted. To help manage these services, the Server Settings page has three buttons (indicated by the arrow in the upper-right corner) labeled and described as follows:

Download Service Logs: To help the operator determine issues related to the performance of EWC, these issues are collected and stored as service logs. To download service logs, click the Download Service Logs button. The log file (named response.html) will be stored in the Downloads folder which can be viewed using a Web browser, as depicted in the following figure.

Service logs of embedded system

Factory Reset: This button will reset EWC to its factory setting.

Restart Services: If any service got hung, this button can restart all the affected services by initiating all services in the proper order to restore operation.

Reboot Server: Rebooting EWC will be the last resort when individual services cannot be restarted in the proper order to restore operation.

(INSERT IMAGE) 

## 3.4 E: Service Monitor -- Grid 


(INSERT IMAGE) 

## 3.5 F: Service Monitor -- Trend Graph 


(INSERT IMAGE) 

## 3.6 G: Service Monitor -- I/O & Overrides 



(INSERT IMAGE) 

### 3.6.1 Inputs: Digital 



(INSERT IMAGE) 

### 3.6.2 Inputs: Analog 


(INSERT IMAGE) 

### 3.6.3 Inputs: ELV 


(INSERT IMAGE) 

### 3.6.4 Outputs: Digital 


(INSERT IMAGE) 

### 3.6.5 Outpus: Analog 


(INSERT IMAGE) 

### 3.6.6 Outputs: SSR 



(INSERT IMAGE) 

### 3.6.7 Outputs: ELV 


(INSERT IMAGE) 

# 4 Setup and Actions


(INSERT IMAGE) 

## 4.1 PLC Actions 


(INSERT IMAGE) 

### 4.1.1 Unlock 



(INSERT IMAGE) 


### 4.1.2 Lock 


(INSERT IMAGE) 

### 4.1.3 Commit 


(INSERT IMAGE) 


### 4.1.4 Restore 


(INSERT IMAGE) 

## 4.2 Chamber Setup 




(INSERT IMAGE) 

### 4.2.1 Import 




(INSERT IMAGE) 

### 4.2.2 Export 



(INSERT IMAGE) 

## 4.3 Actions 

Test technician who has completed GL controller, chamber setup and testing has two options as outlined in the following subsections.   

(INSERT IMAGE) 

### 4.3.1 Ship 

This **Ship** button is intended for test technician who configures and tests the GL system and chamber. After all tests have been completed, the **Ship** button can be press to remove all programs and reset the system to factory default setting. The GL chamber is ready for shipment.  

(INSERT IMAGE) 

### 4.3.2 Logout 

Click the **Logout** button to exit this menu. the write privilege for the Setup menu (see figure below).

![Service page disabled](https://bitbucket.org/repo/yRoG7Eb/images/3162453210-service-page-remote-001.png)

## 1.2 Log into Service 

The Service page is password protected. Contact ESPEC customer service for assistance regarding the password to the Service page. The following procedure outlines the steps to access the Service page via the Menu bar. 

**_Procedure:_** 

1. Select **Setup** on the menu bar (or the Setup button on the home page)
2. Select **Configuration**
3. Select **Service** (see arrow)
4. Enter the password and select **Submit**

    ![Logging in to the Service page](https://bitbucket.org/repo/yRoG7Eb/images/3521979888-login-to-service-menu-001b.png)

Once authentication is successful, the Service page appears as shown below:

![The Service apge](https://bitbucket.org/repo/yRoG7Eb/images/560504880-gl-service-menu-002.png)

The Service page is divided into three groups. 

(INSERT FIGURE HERE)

1. General service configuration options
2. Server setup options
3. PLC and Chamber Setup Actions 

# 2 General Service Configuration Page

This chapter outlines the general configuration options of all components or devices in the GL chamber. 

## 2.1 Analog Input Calibration/Configuration 

Calibration and configuration on all devices in the chamber are configured on this page. Each device consists of Input Value and Calibration. Maximum and minimum input values, scaled value, offset and scale-offset values. They must be entered in the designated location. 

(INSERT IMAGE) 

## 2.2 Control Loop PID Configuration 

The Control Loop PID page consists of one to two configuration panes: Temperature and Humidity. Each pane (see figure below) allows parameter settings for each PID.   

(INSERT IMAGE) 

## 2.3 Digital Input Configuration 

The Digital Input configuration page includes a table listing available alarm triggers. The checkboxes in the second (middle) column can be selected to allow or suppress alarm trigger for each device. As illustrated in the figure below, when the checkbox for a device is selected, the corresponding alarm is suppressed. When an alarm is triggered, it displays its ID and a brief description of the cause.

(INSERT IMAGE) 

## 2.4 Miscellaneous Settings 


## 2.5 Refrigeration Configuration (High Side) 


## 2.6 Refrigeration Configuration (Low Side)


## 2.7 Humidity Control Configuration 


## 2.8 Humidity Gain Table 


## 2.9 Power Saver Dehumid Limit Table 


## 2.10 Power Saver Humid Limit Table 


## 2.11 Dehumid SSR Output Limit Table 


# 3 Server Setup 

## 3.1 A: System Logs

The Server Settings page the entire set of operations and system processes can be monitored, managed and controlled. This page contains a long list of different groups of services to support EWC maintain a smooth operation. Different services are categorized as tabs in the service bar (indicated by the arrow in the figure).


## 3.2 B: Chamber Interface Setup 

The Chamber Interface submenu plays a crucial role in the configuration of EWC and chamber for control and operation. Configuration involves selecting the right chamber category, model type and controller, as well as any optional features available for the said chamber. Next, a proper communication protocol between the chamber and EWC must be established. The type of controller dictates the type of communication protocol.

### 3.2.1 Simple Setup Mode  

Under the Simple option, communication between the chamber and EWC is configured through three predetermined parameters: (1) Chamber Category, (2) Chamber Model and Controller, (3) Communication Interface. They are depicted in the following figure.

### 3.2.2 Expert Setup Mode 

The list of settings in the expert option is a configuration that was applied using the settings in the simple option. All settings initially applied in the simple option were stored in the expert list. Once applied and stored in the expert list, the settings shown in the simple option may not reflect the actual configuration between the chamber and EWC. Therefore, the correct interface and chamber settings must be examined in the list of the expert option.

The expert option offers flexibility for customizing the interface configuration for the intended chamber. Only an operator with knowledge of the PLC configuration and the yaml syntax should modify the settings. Knowledge of the PLC features and its I/O modules is required to successfully configure EWC to connect to and use the chamber. The expert option consists of a list or set of parameters structured in yaml syntax, as depicted in the following figure. EWC scans this file and parses the parameters to apply the settings for chamber operation.

The contents in this yaml file begins with the sample rate configuration and the type of interface used for communication, indicated by the arrow. The list continues with all the available features and specifications of the chamber that include temperature, humidity and vibration range.

Custom configuration can follow any one of these two methods:

Content Modification: Modify the contents of the yaml file, with an appropriate yaml syntax and data structure. For the new settings to take effect, click the Save button.

Uploading Yaml File: Click the Import button to upload the yaml configuration file from the local computer. The contents of this file must follow the syntax and data structure of yaml.

It is important to have a backup of the original yaml file listed on this page. Click the Export button (down-arrow) in the upper-right corner to download the yaml file to store on the local computer. This file can be used to quickly restore the chamber interface settings.

## 3.3 C: Setting Database 

### 3.3.1 Chambers

This section provides information for chamber configuration using the Expert configuration mode. 

### 3.3.2 Chambers Vars 


### 3.3.3 System Vars 


## 3.4 D: Server 

The Server Settings page is the ``flight control center'' for EWC, where the entire set of operations and system processes can be monitored, managed and controlled. This page contains a long list of different groups of services to support EWC maintain a smooth operation. Different services are categorized as tabs in the service bar (indicated by the arrow in the figure).

By default, the Server Settings page displays the Server tab (see the following figure) that provides the status of hardware and software resources of EWC, grouped into five separate panes: (1) Processor, (2) Memory, (3) Storage, (4) Processes and (5) Miscellaneous.

The Processor pane provides a quick summary of the CPU clock speed, its status and current utilization. Available physical memory (called RAM) displayed in the Memory pane can be used to assess EWC's performance if it suddenly becomes non-responsive.

Information about the embedded system and EWC itself is revealed in the Storage pane which lists the partitions and their current usage. The embedded system is kept secured with the root partition (called /) mounted as read-only, designated under the Mode column as RO. The first root partition being used by the embedded system is /dev/mmcblk0p2. The second root partition (inactive and thus not listed) uses /dev/mmcblk0p3 as its device name. This partition will be used to perform a system update to switch EWC to run on it upon a successful update; and the process perpetuates between /dev/mmcblk0p2 and /dev/mmcblk0p3 indefinitely for as long as update requires.

Data collected from the chamber will be stored on a separate storage device with 8GB of storage capacity mounted as /appdata. An operator can use this information to determine when the logged data will use up all the available storage space and when it should be deleted to free up storage space. EWC also monitors the size of the data file to ensure there is always enough storage space for it.

A list of different services (i.e., processes) is depicted under the Processes pane, showing all currently running processes that are supporting EWC and its operations. All of which are being managed (or controlled) by the services in the SERVICE tab. The Miscellaneous pane keeps a log of EWC operation, such as uptime or downtime.

The second tab in the service bar is SERVICE API-CHAMBER. This tab (indicated by the arrow) manages a process called wsgi which is responsible for defining a standard interface for communication between an application or framework and a web server. It basically defines an API interface to support other protocols.


Over time, disruption by various conditions may affect these services. Sometimes, a certain set of services (called daemons) running in the background may get interrupted or hung and must be restarted to bring them back to normal operation. Individual services that hang can also be restarted. To help manage these services, the Server Settings page has three buttons (indicated by the arrow in the upper-right corner) labeled and described as follows:

Download Service Logs: To help the operator determine issues related to the performance of EWC, these issues are collected and stored as service logs. To download service logs, click the Download Service Logs button. The log file (named response.html) will be stored in the Downloads folder which can be viewed using a Web browser, as depicted in the following figure.

Service logs of embedded system

Factory Reset: This button will reset EWC to its factory setting.

Restart Services: If any service got hung, this button can restart all the affected services by initiating all services in the proper order to restore operation.

Reboot Server: Rebooting EWC will be the last resort when individual services cannot be restarted in the proper order to restore operation.

## 3.4 E: Service Monitor -- Grid 


## 3.5 F: Service Monitor -- Trend Graph 



## 3.6 G: Service Monitor -- I/O & Overrides 


### 3.6.1 Inputs: Digital 


### 3.6.2 Inputs: Analog 


### 3.6.3 Inputs: ELV 


### 3.6.4 Outputs: Digital 


### 3.6.5 Outpus: Analog 


### 3.6.6 Outputs: SSR 


### 3.6.7 Outputs: ELV 

# 4 Setup and Actions

## 4.1 PLC Actions 

### 4.1.1 Unlock 

### 4.1.2 Lock 

### 4.1.3 Commit 

### 4.1.4 Restore 


## 4.2 Chamber Setup 

### 4.2.1 Import 

### 4.2.2 Export 

## 4.3 Actions 

Test technician who has completed GL controller, chamber setup and testing has two options as outlined in the following subsections.   

### 4.3.1 Ship 

This **Ship** button is intended for test technician who configures and tests the GL system and chamber. After all tests have been completed, the **Ship** button can be press to remove all programs and reset the system to factory default setting. The GL chamber is ready for shipment.  

### 4.3.2 Logout 

Click the **Logout** button to exit this menu. 